HOL stands for Hyper Object Logic.

HOL is the WWN equivalent for the WWW JavaScript.

HOL scripts will be able to run logic and operate objects from all WWN standards.

Acting like the main bridge between visualization and interaction.

The first version of HOL probably will be slow, but it will get better over time.

DISCLAIMER: A first draft version of the HOL scripting language was started but it will require a great deal of effort in order to get good enough to be actually usable that I (Vinie) decided to postpone it until the HON standard is in a more complete state.

If you have interest and knowledge for creating the HOL scripting standard and want to join the project development please do reach out!

***
The HOL Script Language is highly based on C# so most of the language patterns and data types will be supported over time.

If you find any key patterns or data type missing, please send us a message, thanks for the collaboration.
***

`space`<br>
The space variable identifies the current space that the object is child of. Use it to get the parent space.
* `space.camera`<br>
The camera variable can be used to access the camera. Is important to mention that there is only one camera object in the space. (TODO: Virtual Cameras)

`this`<br>
The this variable identifies the current object that has the HOL script attached into it.<br>
* `this.name (G/S)`<br>
Return the name variable of the object, if not set in the HON file it will return null.<br>
`this.id (G/S)`<br>
Return the id variable of the object, if not set in the HON file it will return null.<br>
`this.mesh (G)`<br>
Return the mesh data of the object, if not set in HON file it will return null.<br>
`this.text (G/S)`<br>
Return the text of a object that has a text object, if not it will return null.<br>



