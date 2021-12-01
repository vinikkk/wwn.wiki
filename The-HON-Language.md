HON stands for Hyper Object Notation.

Why not use a existing standard like JSON or YAML?
Altho we are familiar with these standards we believe that the Nexus should be very accessible by anyone that want to join, YAML is great but very complex to fully understand, while JSON is simpler and there are very powerful parsers, we believe that there are a bit of bureocracy that can be abstracted by a simpler version of it, so HON is heavily based on JSON but not the same.

It is inspired by the HTML standard function in the WWW, based on the JSON standard but simplified in order to better fit the new WWN paradigm.

Here you can find examples, documentation and proposals for this nascent standard.

Below you find the first version and comparison of the already Web standards and the new proposed Nexus standards.

# Space Container
* `space`<br>
The space container represents a set space within the WWN standards. It is where all objects from a given space are created and live.

## Space Slicing and Loading
It is known that the WWN standards will evolve and demand more performance over time. To prepare for that, the WWN Standard defines a simple but efficient approach towards data streaming into the space.<br>

The parsing process is split into a few steps in order to ensure optimal data processing.<br>
1. Positional Slicing<br>
It will run over the HON file and set up a dictionary using the rounded position of the object as a key, and a list of pseudo-object as values.<br>
2. Avatar Localized Loading<br>
Once the Avatar position is known, it is used as an index to load each world slice over time in a position-centric manner.<br>
3. Distance Based LOD Streaming<br>
In conjunction with the previous point, this will define what level of detail should be downloaded first based on the position of the avatar, this will ensure that a minimal amount of data is transferred and the game loads faster at the first time.<br>

It is important to remember that this system will have this behaviour even if the project only contains the main assets to be downloaded, the LOD version of the assets is an optional step towards a smoother experience for the final user.<br>

# Object Container
* `obj {}`<br>
The object container is one of the main containers of WWN, it describes what structure an object has and what it encapsulates.

* * Some parameters can be added to the object in order to add extra details of such object, as such:<br>
`name "This Is The Object Name"`<br>
The name parameter access the name variable of a object.<br>
`src This/Is/The/Path`<br>
The source parameter points towards an object file on a disk that should be loaded and used as a base for the creation of the object.<br>
`id ThisIsTheID`<br>
The id parameter enables SHADE and HOL scripts to find this object and work with it.<br>
`mesh Mesh/Path/MeshName`<br>
The mesh parameter points towards a mesh file on disk that should be loaded and set as a mesh component to the object.<br>
WWN only supports glTF binary files at the moment, so the extension '.glb' is expected, any other format will cause errors.<br>
`text "This is the text"`<br>
The text parameter creates a 3D text component and adds the given value to it.<br>
`color R,G,B`<br>
The color parameter defines the color used in the main color (R,G,B) parameter of the material being used by the object.<br>
`style The/Style/Path/StyleName` or `style wood`<br>
The style parameter defines which material style will be loaded into the object, it can be a default style or a custom one.<br>
`texture color The/Texture/Path/ColorTextureName depth The/Texture/Path/DepthTextureName`<br>
The texture parameter defines the textures used in the main texture parameter of the SHADE being used by the object.<br>
The expected parameters for texture are:<br>
`color The/Texture/Path/TextureName`: Defines the texture to load in the Albedo (RGB) + Opacity (A) slot of the material.<br>
`depth The/Texture/Path/TextureName`: Defines the texture to load in the Normal (RGB) + Height (A) slot of the material.<br>
`feel The/Texture/Path/TextureName`: Defines the texture to load in the Roughness (R) + Metallic (G) + Ambient Occlusion (B) + Emissive Mask (A) slot of the material.<br>
`logic Logic/Script/Path/LogicScriptName`<br>
The logic parameter points to the HOL file in disk that will be used to run logic on the object or its children. The '.hol' extension is inferred.<br>
`pos x,y,z`<br>
The position parameter defines the LOCAL position of the object in relation to its parent object.<br>
`wpos x,y,z `<br>
The world position parameter defines the WORLD/GLOBAL position of the object in relation to the space it lives in.<br>
`rot x,y,z`<br>
The rotation parameter defines the LOCAL rotation of the object.<br>
`scale x,y,z`<br>
The scale parameter defines the LOCAL scale of the object.<be>

## Camera Object Type
* `camera {}`<br>
The camera object is a special type of object that defines the virtual camera settings in the current space.<br>
* * The camera object has the following parameters:<br>
TBD

## Light Object Type
* `light {}`<br>
The light object is a special type of object that defines the light settings of a light object.<br>
* * The light object have the following parameters:<br>
`type directional`<br>
The type parameter define the type of light used in this particular light object. The types are: Directional, Point, Spot and Area.<br>
`color r,g,b`<br>
The color parameter define the colors of the light.<br>
`intensity 1`<br>
The intensity parameter define the light intensity.<be>

## Particle Object Type
* `"particle": {}`<br>
The particle object defines a particle system.<br>
* * The particle object have the following parameters:<br>
TBD