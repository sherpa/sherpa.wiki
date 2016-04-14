The following discusses model evaluation in Sherpa 4.8 and some thoughts on where things could be changed. It deals with model evaluation at a lower level than provided by the UI layer (which only ever evaluates the model implicitly - be it with a call to `calc_stat` or `plot_fit`).

Consider a model expression `mdl`, which may be a single component or some combination of components. Examples include:

```
mdl = sherpa.ui.gauss1d.g1
mdl = 2 * (sherpa.ui.gauss1d.g1 + sherpa.ui.powlaw1d.p1) + sherpa.ui.polynom1d.p1
```

Models are called with the grid on which they are to be evaluated. Examples include:

* 1D non-integrated: `mdl(x)`

* 1D integrated: `mdl(xlow, xhigh)`

* 2D non-integrated: `mdl(x0, x1)`

* 2D integrated: `mdl(x0low, x0high, x1low, x1high)`

The input arrays are assumed to be 1D, as is the output. The choice of the grids is made either by the user, explicitly when calling `mdl` as shown above, or by Sherpa, in which case it is determined by the grid of the data set (including any filter).

Note that some models - in particular the XSPEC models - will check the grid *each time* that the model is evaluated (e.g. to validate the input, or convert values - such as Angstrom to keV).

## Issues

There are several issues (not listed in any specific order):

* Model cache

There are times when it is an optimisation to cache the model result (e.g. because in a fit all the parameters are fixed). Sherpa has support for this, but it is controlled by the model instance. However, this is probably not the correct place to do it, since it is a combination of the model parameters - which is determined by the model instance - and the grid sent to the model which determines whether the cache can be used. There currently isn't really an obvious object which has this knowledge for the general case. It could be controlled by the Sherpa dataset object, but this would need some thought to see if it is useful.

There is also the possibility for different cache strategies being used.

It might be interesting to try [Joblib](https://pythonhosted.org/joblib/) for its approach to memoization (but note that it is BSD licensed). 

* Reduce repetition/memory use

If there is any need by the model to check the input grid - such as the XSPEC models - then there could be an advantage to having a scheme where the system queries the model given a grid to get some status information, then the model is evaluated using some (or all) of this status information. This would only really make sense if the model is to be evaluated multiple times, such as during a fit.

* Handle filtering

Some models - such as convolution-style (PSF) and table models - have a `fold` method, since they
need to know what the full grid is, even though some of the data is to be filtered out. This is similar
to the cache issue, in that what object should be "in control" of the full evaluation. The current
approach breaks the (implied) contract we have with model components, that they can be used with any grid
or data set.

As a "straw person" idea: the model should be supplied with enough information to know what the full grid is, and the required grid, so that it can chose what to evaluate. Some models would want to change the information sent to sub-components; for example, a convolution-style model would probably want the model it is to convolve to be evaluated on the full grid, then it can apply the convolution, and apply any filtering.

* Creating model instances (e.g. table models or convolution-style models): do we need `load_XXX`?

Rather than

    >>> ui.load_psf('psf', 'psf.fits')
    >>> ui.set_source(ui.const2d.bgnd + ui.gauss2d.src)
    >>> ui.set_psf(psf)

I would prefer to be able to use a syntax where these model components behave more like standard Sherpa
models, so something like the following hypothetical `psf2d` model

    >>> ui.set_source(ui.const2d.bgnd + ui.psf2d.psf(ui.gauss2d.src))
    >>> psf.filename = 'psf.fits'

where the syntax `psf(model)` means that the `psf` component has access to the `model` component (in this case to do a convolution). Note that the two examples are not quite the same, in that the convolution is only applied to the `src` component in the second case. This somewhat mirrors the RMF instrument model case, although there the creation of the RMF model instance is not as obvious as in this example.