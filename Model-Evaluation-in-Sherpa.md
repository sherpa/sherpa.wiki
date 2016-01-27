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

* Reduce repetition/memory use

If there is any need by the model to check the input grid - such as the XSPEC models - then there could be an advantage to having a scheme where the system queries the model given a grid to get some status information, then the model is evaluated using some (or all) of this status information. This would only really make sense if the model is to be evaluated multiple times, such as during a fit.

* Handle filtering

To be written.

* Creating model instances (e.g. table models or convolution-style models): do we need `load_XXX`?

To be written.