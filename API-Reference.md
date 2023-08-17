# LightingEngine class
A class for managing lighting effects within a Pygame environment.

## Methods

### `__init__(native_res, lightmap_res)`

Initialize the lighting engine.

Args:
- `native_res (tuple[int, int])`: Native resolution of the game (width, height).
- `lightmap_res (tuple[int, int])`: Lightmap resolution (width, height).

### `surface_to_texture(sfc)`

Convert a pygame.Surface to a moderngl.Texture.

Args:
- `sfc (pygame.Surface)`: Surface to convert.

Returns:
- `moderngl.Texture`: Converted texture.

### `load_texture(path)`

Load a texture from a file.

Args:
- `path (str)`: Path to the texture file.

Returns:
- moderngl.Texture: Loaded texture.

### `clear(R = 0, G = 0, B = 0, A = 255)`

Clear the background with a color.

Args:
- `R (int or tuple[int])`: Red component value or tuple containing RGB or RGBA values (0-255).
- `G (int)`: Green component value (0-255).
- `B (int)`: Blue component value (0-255).
- `A (int)`: Alpha component value (0-255).

### `blit_texture(tex, layer, dest, source)`

Blit a texture onto a specified layer's framebuffer.

Args:
- `tex (moderngl.Texture)`: Texture to blit.
- `layer (Layer)`: Layer to blit the texture onto.
- `dest (pygame.Rect)`: Destination rectangle.
- `source (pygame.Rect)`: Source rectangle from the texture.

### `render_texture(tex, layer, dest, source)`

Render a texture onto a specified layer's framebuffer using the draw shader.

Args:
- `tex (moderngl.Texture)`: Texture to blit.
- `layer (Layer)`: Layer to blit the texture onto.
- `dest (pygame.Rect)`: Destination rectangle.
- `source (pygame.Rect)`: Source rectangle from the texture.

### `render()`

Render the lighting effects onto the screen.

Clears intermediate buffers, renders lights onto the double buffer,
blurs the lightmap for soft shadows, and renders background and foreground.

This method is responsible for the final rendering of lighting effects onto the screen.

### `set_ambient(R = 0, G = 0, B = 0, A = 255)`

Set the ambient light color.

Args:
- `R (int or tuple[int])`: Red component value or tuple containing RGB or RGBA values (0-255).
- `G (int)`: Green component value (0-255).
- `B (int)`: Blue component value (0-255).
- `A (int)`: Alpha component value (0-255).

### `get_ambient()`

Get the ambient light color.

Returns:
- `tuple[int, int, int, int]`: Ambient light color in 0-255 scale (R, G, B, A).


### `set_filter(layer, filter)`

Set the filter for a specific layer's texture.

Args:
- `layer (Layer)`: The layer to apply the filter to.
- `filter (tuple[Constant, Constant])`: The filter to apply to the texture, can be `NEAREST` or `LINEAR`.

### `set_aomap_filter(filter)`

Set the aomap's filter.

Args:
- `filter (tuple[Constant, Constant])`: The filter to apply to the texture, can be `NEAREST` or `LINEAR`.

## Attributes

### `lights (list[PointLight])`

List of all lights.

- Example 1:
  
  Add a new light to the engine `lighting_engine` at position (100, 100):
  ```py
  light = PointLight(position=(100, 100))
  lighting_engine.lights.append(light)
  ```

- Example 2:

  Remove all the lights:
  ```py
  lighting_engine.lights.clear()
  ```
  
  Alternatively, you can do:
  ```py
  lighting_engine.lights = []
  ```

### `hulls (list[Hull])`

List of hulls.

### `shadow_blur_radius (int)`

Gaussian blur radius used for shadow softening. Check out [How to get harder/softer shadows?](https://github.com/MarkelZ/pygame-light2d/wiki/FAQ#how-to-get-hardersofter-shadows) for more info.

### `ctx (moderngl.Context)`

moderngl context used for the lighting. This attribute should not be accessed in the normal use case of the lighting engine, but it is still accessible because it may be helpful in some specific situations, such as for debugging.
