The WWN materials are a set of pre-curated textures and shaders that follow the WWN guidelines and are available as default Material Styles.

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

If you would like to extend or discuss this in any way, please join our [Reddit](https://www.reddit.com/r/WWM/) and bring up the topic :)

All the textures used in the default Material Styles are from the following open source libraries:<br>
[cgbookcase.com](https://www.cgbookcase.com/textures)<br>

# Default Material Styles
- Ground
- - Dirt: dirt-01
- - Grass: grass-01
- - Sand: sand-01
- - Paving Stone: paving-stone-01
- Wood
- - Polished Wood: polished-wood-01
- - Parquet Flooring: parquet-01
- - Bark: bark-01
- Stone
- - Granite: granite-01
- - Marble: marble-01
- Rocks
- - Rock: rock-01
- - Mossy Rock: mossy-rock-01
- Concrete
- - Concrete Wall: concrete-wall-01
- - Polished Concrete: polished-concrete-01
- Fabric
- - Cotton:: cotton-01
- - Carpet: carpet-01
- - Leather: leather-01
- Patterns
- - Pattern 01: pattern-01
- - Pattern 02: pattern-02
- - Pattern 03: pattern-03
- - Pattern 04: pattern-04
- - Pattern 05: pattern-05
- - Pattern 06: pattern-06

## Special Material Style
These materials are very specific and require their own set of parameters and shaders to work as intended.
- Glass
- Foliage