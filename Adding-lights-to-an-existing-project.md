This section covers two different ways to add lighting effects to an already existing project, [Method 1](https://github.com/MarkelZ/pygame-light2d/wiki/Adding-lights-to-an-existing-project#method-1) and [Method 2](https://github.com/MarkelZ/pygame-light2d/wiki/Adding-lights-to-an-existing-project#method-2).

# Method 1

This method requires minimal changes to the source code of the project, but it will a bit more inefficient (around 4 ms) than the second method.

Start by importing `pygame-light2d` along your other imports:

```py
import pygame_light2d as pl2d
from pygame_light2d import LightingEngine, PointLight, Hull
```

After initializing `pygame` with a given screen resolution `screen_res`, initialize the lighting engine:

```py
lights_engine = LightingEngine(
    native_res=screen_res, lightmap_res=(int(screen_width/2.5), int(screen_height/2.5)))
```

Here, we set the native resolution to `screen_res`, which means that coordinates will be given in screen coordinates, such as the position of a light or the area where you want to render a sprite. 

We also initialize the light map to a resolution 2.5x lower than the screen, to get softer shadows and to have the lights render faster.

You can specify the ambient light:

```py
lights_engine.set_ambient(128, 128, 128, 128)
```

You can add lights and hulls at any moment during runtime by modifying the `lights_engine.lights` and `lights_engine.hulls` lists. Since they are lists, you can perform any list operation on them.

For example, let's add a light with blue color:

```py
light = PointLight(position=(100, 100), power=1., radius=250)
light.set_color(50, 100, 200, 200)
lights_engine.lights.append(light)
```

The position (100, 100) and radius 250 are given in native coordinates, which in this case are screen coordinates. For instance, the light will have a radius of 250 screen-pixels.

To give an example of how to add a hull, let's add a square at position (125, 50) with side-length 75:

```py
vertices = [(125, 50), (200, 50), (200, 125), (125, 125)]
hull = Hull(vertices)
lights_engine.hulls.append(hull)
```

At the beginning of your draw call, before you start drawing anything, the lighting engine's surfaces should be cleared:

```py
lights_engine.clear(0, 0, 0, 255)
```

We have cleared it with solid black color.

Your lights are probably being rendered onto a pygame surface. It is the argument that you give to pygame when drawing something:

```py
pygame.draw.circle(surface, ...)
```

You may also be drawing the shapes directly onto the screen, but the screen is also a pygame Surface, so the same principles apply.

At the very end of the draw, after you are done drawing things onto some surface `surface` (again, it could also be the screen), you probably update the display with `pygame.display.flip()` or `pygame.display.update()`.

We will add code for rendering lights right before the `pygame` display update call.

First, convert the surface to an OpenGL texture:

```py
tex = lights_engine.surface_to_texture(surface)
```

Now you have to render the texture `tex` at the background. Textures appearing in the background will be affected by the lights and shadows, whereas foreground textures appear in full brightness, unaffected by the lighting.

```py
lights_engine.render_texture(
    tex, pl2d.BACKGROUND,
    pygame.Rect(0, 0, tex.width, tex.height),
    pygame.Rect(0, 0, tex.width, tex.height))
```

Now we can render the lights:

```py
lights_engine.render()
```

Finally, if you are using `pygame.display.update()` please use `pygame.display.flip()` instead.

After all this, you should see a light and a shadow of a square shape on the screen!

As a last remark, if you want to show something in the foreground, such as the HUD, you want to use the foreground layer.

For that, first load the sprite that you want to render in the foreground as an OpenGL texture:

```py
sprite = lighting_engine.load_texture('path/to/sprite.png')
```

And render it in the foreground, **before** the `lighting_engine.render()` call:

```py
lights_engine.render_texture(
    sprite, pl2d.FOREGROUND,
    pygame.Rect(x, y, sprite.width, sprite.height),
    pygame.Rect(0, 0, sprite.width, sprite.height))
```

# Method 2


