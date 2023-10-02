This section covers two different ways to add lighting effects to an already existing project, [Method 1](https://github.com/MarkelZ/pygame-light2d/wiki/Adding-lights-to-an-existing-project#method-1) and [Method 2](https://github.com/MarkelZ/pygame-light2d/wiki/Adding-lights-to-an-existing-project#method-2).

It is assumed that you have already installed `pygame-light2d`. If not, please follow the instructions in the [README](https://github.com/MarkelZ/pygame-light2d/).

# Method 1

This method requires minimal changes to the source code of the project, but it will a bit more inefficient (around 4 ms) than the second method.

Start by importing `pygame-light2d` along your other imports:

```py
import pygame_light2d as pl2d
from pygame_light2d import LightingEngine, PointLight, Hull
```

After initializing `pygame` with `pygame.init()`, remove the line of code that creates the window with `pygame.display.set_mode(...)`. The engine will do this for you with the appropriate OpenGL settings.

Now, initialize the lighting engine with the screen resolution `screen_res`:

```py
screen_res = (1280, 720)
lights_engine = LightingEngine(
    screen_res=screen_res, native_res=screen_res, lightmap_res=(int(screen_res[0]/2.5), int(screen_res[1]/2.5)))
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

In your project, the game objects are currently being rendered onto a `pygame` surface. It is the argument that you give to pygame when drawing something:

```py
pygame.draw.circle(surface, ...)
```

You may also be drawing the shapes directly onto the screen, but the screen is also a pygame Surface, so the same principles apply.

At the very end of the draw, after you are done drawing things onto some surface `surface` (again, it could also be the screen), you probably update the display with `pygame.display.flip()` or `pygame.display.update()`.

We will add code for rendering lights right before the `pygame` display update call.

First, convert the surface to a temporary OpenGL texture:

```py
tex = lights_engine.surface_to_texture(surface)
```

Now you have to render the texture `tex` to the background layer. Textures appearing in the background will be affected by the lights and shadows, whereas foreground textures appear in full brightness, unaffected by the lighting.

```py
lights_engine.render_texture(
    tex, pl2d.BACKGROUND,
    pygame.Rect(0, 0, tex.width, tex.height),
    pygame.Rect(0, 0, tex.width, tex.height))
```

Once the temporary texture is rendered to the background layer, you need to release its data:

```py
tex.release()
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
image = lighting_engine.load_texture('path/to/image.png')
```

And render it in the foreground, **before** the `lighting_engine.render()` call:

```py
lights_engine.render_texture(
    image, pl2d.FOREGROUND,
    pygame.Rect(x, y, image.width, image.height),
    pygame.Rect(0, 0, image.width, image.height))
```

# Method 2

This method requires more changes than the first method, but it is also a bit more efficient.

Start by importing `pygame-light2d` along your other imports:

```py
import pygame_light2d as pl2d
from pygame_light2d import LightingEngine, PointLight, Hull
```

After initializing `pygame` with `pygame.init()`, remove the line of code that creates the window with `pygame.display.set_mode(...)`. The engine will do this for you with the appropriate OpenGL settings.

Now, initialize the lighting engine with the screen resolution `screen_res`:

```py
screen_res = (1280, 720)
lights_engine = LightingEngine(
    screen_res=screen_res, native_res=screen_res, lightmap_res=(int(screen_res[0]/2.5), int(screen_res[1]/2.5)))
```

Here, we set the native resolution to `screen_res`, which means that coordinates will be given in screen coordinates, such as the position of a light or the area where you want to render a sprite. 

We also initialize the light map to a resolution 2.5x lower than the screen, to get softer shadows and to have the lights render faster.

If you want a pixel-art game, you can set the native resolution of the engine to the native resolution of your game, and then the engine will stretch the scene to fit the screen. So, if your game's native resolution is 320x180 and you initialize the `pygame` screen to be 1280x720, the game scene will be rendered at 320x180 and stretched to fit the 1280x720 screen, creating 4x4 pixels.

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

Now we will replace most `pygame` render functions with functions that the lighting engine offers. 

In pygame, an image is loaded as follows:

```py
image = pygame.image.load(`path/to/image.png`)
```

Replace such lines with this:

```py
image = lights_engine.load_texture('path/to/image.png')
```

You may also be drawing primitive shapes as pygame surfaces. For example, if you want a red square you may be doing this:

```py
image = pygame.Surface([width, height])
color = (255, 0, 0)
image.fill(color)
pygame.draw.circle(surface, color, pos, radius)
```

In that case, you need to convert the pygame surface to a **temporary** OpenGL texture:

```py
image = lights_engine.surface_to_texture(pygame_image)
```

Since this texture is temporary, you will need to manually free its data after rendering it. We will tell you how to do it later in this tutorial. It is important to note that you only need to free the data if the texture is temporary, in other words, if it is only useful for one game frame and it should be disposed afterwards. 

In the game loop, at the beginning of your draw call, before you start drawing anything, the lighting engine's surfaces should be cleared:

```py
lights_engine.clear(0, 0, 0, 255)
```

We have cleared it with solid black color.

Now you need to go through every blit call in the code, such as this one:

```py
screen.blit(image, dest, area)
```

and replace such lines with this:

```py
lights_engine.render_texture(image, pl2d.BACKGROUND, dest, area)
```

Here, `dest` and `area` are the same as in [pygame.Surface.blit](https://www.pygame.org/docs/ref/surface.html#pygame.Surface.blit). The only difference is that you have to explicitly give both rect values.

If you want the sprite to not be affected by the lighting, such as an HUD element, you need to render it in the foreground instead:

```py
lights_engine.render_texture(image, pl2d.FOREGROUND, dest, area)
```

If the texture that you drew is temporary, you need to free its data as we mentioned earlier. To do so, call `release`:

```py
image.release()
```

At the very end of the draw, you may currently update the display with either `pygame.display.flip` or `pygame.display.update`.

Right before that, add this line for rendering the lights:

```py
lights_engine.render()
```

Finally, if you are using `pygame.display.update()` please use `pygame.display.flip()` instead.

After all this, you should see a light and a shadow of a square shape on the screen!
