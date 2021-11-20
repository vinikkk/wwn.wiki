HON stands for Hyper Object Notation.

Why not use a existing standard like JSON or YAML?
Altho we are familiar with these standards we believe that the Nexus should very accessible by anyone that want to join, YAML is great but very complex to fully understand, while JSON is simpler and there are very powerful parsers, we believe that there are a bit of bureocracy that can be abstracted by a simpler version of it, so HON is heavily based on JSON but not the same.

It is inspired by the HTML standard function in the WWW, based on the JSON standard but simplified in order to better fit the new WWN paradigm.

Here you can find examples, documentation and proposals for this nascent standard.

Below you find the first version and comparison of the already Web standards and the new proposed Nexus standards.

* `space`<br>
The space container represents a set space within the WWN standards. It is where all objects from a given space are created and live.

* * `space { camera {} }`<br>
The camera parameter receives a camera object to define camera settings for the current space.

* `obj {}`<br>
The object container is one of the main containers of WWN, it describes what structure a object has and what is encapsulates.

* * Some parameter can be added to the object in order to add extra details of such object, as such:<br>
`obj { name "" }`<br>
The name parameter access the name variable of a object.<br>
`obj { src "" }`<br>
The source parameter points towards a object file on disk that should be loaded and used as a base for the creation of the object.<br>
`obj { id "" }`<br>
The id parameter enables SHADE and HOL scripts to find this object and work with it.<br>
`obj { mesh "" }`<br>
The mesh parameter points towards a mesh file on disk that should be loaded and set as a mesh component to the object.<br>
`obj { text "" }`<br>
The text parameter creates a 3D text component and adds the given value to it.<br>
`obj { color "" }`<br>
The color parameter defines the color used in the main color parameter of the SHADE being used by the object.<br>
`obj { texture "" }`<br>
The texture parameter defines the texture used in the main texture parameter of the SHADE being used by the object.<br>
`obj { shade "" }`<br>
The shade parameter points to the SHADE file in disk that will be used to render the object.<br>
`obj { logic "" }`<br>
The logic parameter points to the HOL file in disk that will be used to run logic on the object or its childs.<br>
`obj { textures [...] }`<br>
The textures parameter points to a list of texture objects that point to files on disk that will be loaded in the SHADE material of the object.<br>
`obj { pos x,y,z }`<br>
The position parameter defines the LOCAL position of the object in relation to its parent, that could be another object.<br>
`obj { wpos: x,y,z }`<br>
The world position parameter defines the WORLD/GLOBAL position of the object in relation to the space it lives in.<br>
`obj { rot x,y,z }`<br>
The rotation parameter defines the rotation of the object.<br>
`obj { scale x,y,z }`<br>
The scale parameter defines the local scale of the object.<br>
`obj { childs [...] }`<br>
The childs parameter defines a list of child objects that will be created inside of the object that owns the list.<br>


* `texture "SHADE-field","Path"`<br>
The texture object define a SHADE field and a path on disk to load the texture in the defined SHADE field of a object.<br>

* `camera {}`<br>
The camera object defines the virtual camera settings in the current space.<br>
* * The camera object have the following parameters:<br>
TBD

* `light {}`<br>
The light object defines the light settings.<br>
* * The light object have the following parameters:<br>
`light { type directional }`<br>
The type parameter define the type of light used in this particular light object. The types are: Directional, Point, Spot and Area.<br>
`light { color r,g,b }`<br>
The color parameter define the colors of the light.<br>
`light { intensity 1 }`<br>
The intensity parameter define the light intensity.<br>

* `"particle": {}`<br>
The particle object defines a particle system.<br>
* * The particle object have the following parameters:<br>