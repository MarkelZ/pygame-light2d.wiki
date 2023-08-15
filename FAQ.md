## How to get harder/softer shadows?

Shadow softness is given by the variable `shadow_blur_radius` in `LightingEngine`. By default, this variable is set to 5. 

- The higher the value of this variable is, the softer shadows will look. Note that increasing the value of this variable also increases the computational cost. 

  If you want to have very soft shadows, it is more efficient to instead downscale the resolution of the lightmap when initializing the engine. That is, set the `lightmap_res` argument to a lower resolution when constructing the lighting engine.

- For harder shadows, decrease the value of `shadow_blur_radius`. For fully hard shadows, you want to set it to 1. 

  Keep in mind that if the lightmap has a lower resolution than the screen, it will still have some blur to it due to upscaling.

  If you want pixel-perfect shadows, you need to do the following:

```py
lights_engine.set_aomap_filter((pl2d.NEAREST, pl2d.NEAREST))
```