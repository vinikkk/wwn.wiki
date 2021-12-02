The WWN materials are a set of pre-curated textures and shaders that follow the WWN guidelines.

Custom materials are also supported by the standard through the creation of Custom Material Styles.

All materials shading within the WWN standard are adaptable, altho a preferred shading can be set, the users can override this option on the settings in order to have the materials to render in the way they are more comfortable with.

This means that all WWN shaders will support the same inputs across the board, this way all materials will be shader agnostic.

The base shaders will be provided in GLSL language in this repo, nonetheless, we encourage new browsers to experiment and improve these shaders at their own discretion while following the minimal guidelines.

# Shader Input Standard
All shaders should support the following inputs, even if not used.

### Textures
This texture grouping follows the CDF (Color, Depth, and Feel) pattern. A Substance Painter Export Profile will be provided.
- Albedo (RGB) + Opacity (A)
- Normal (RGB) + Height (A)
- Roughness (R) + Metallic (G) + Ambient Occlusion (B) + Emissive Mask (A)

### Color
- Albedo Tint
- Emissive Color

### Floats
- Emissive Intensity

Altho there are several other texture inputs that can be added, at present these are a very well-known cross-industry PBR standard.

If you would like to extend or discuss this in anyway, please join our [Reddit](https://www.reddit.com/r/WWM/) and bring up the topic :)

# Default Material Styles
- Wood
- Water
- Cement
- Grass
- Sand
- Rocks
- Foliage