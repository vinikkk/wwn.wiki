In order access the WWN, the user needs a browser that interprets the WWN standards.

While the WWN is being born, the first "Nexus Browser" will be created in Unity 3D since it is my known 3D engine.

We know there are other engines with different capabilities and optimizations, we do encourage you to implement the WWN standards on them and add to this repo if you feel like it, share your ideas on the community [Reddit](https://www.reddit.com/r/WWM/)

A new 3D engine will need to be created to fully power the user interaction layer in the future since current engines might not be flexible enough for what the WWN needs.

Interestingly enough, I can see new browsers being born every day in the future and that makes me happy :)
***
For any given browser to use the WWN standards it will need a few fundamental blocks, those are:
* A 3D Engine
It is necessary since all the spaces will be expected to be 3D, altho they may be 2D, the underlying engine will be 3D.
* Parsers will get the standards defined by the WWN and translate those to the browser engine. There are 4 main parsers that are necessary at the moment:
* * HON Parser
Hyper Object Notation is the structural description of a space, it defines where the objects are, what logic they run, their visuals, etc.
* * HOL Script Parser
Hyper Object Logic scripts are very similar to C#, but are loadable at runtime and can drive the objects defined in the HON structure.
* * SHADE Parser
SHADE is a high level abstraction of shader language, at the moment it is not being developed since it requires either a custom engine or a workaround.
* A Executable<br>
The executable can be any platform, even web, the goal is to make a executable the receives and loads WWN standardized data.