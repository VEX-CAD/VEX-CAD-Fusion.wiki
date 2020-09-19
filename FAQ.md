# This is the official FAQ page for the VEX Fusion Library made by VEX CAD.  If you aren’t in the community, [join the VEX CAD Discord](https://discord.gg/BKV3DJm)!

Everything under [Global](#Global) can be used for the entire library.  Anything after that is <ins>**VERSION SPECIFIC**</ins>.

Please read [Global](#Global) and the version you are running before asking a question in #help on Discord. 


## Global
### How do I download Autodesk Fusion 360 for free?
[Follow this link for a free educational license](https://www.autodesk.com/products/fusion-360/students-teachers-educators).  <ins>You may have to confirm your enrollment at a school with a document of some sort</ins>.

## Specific to v1.0.0
### How do I install the Library?
[Download the Library](https://github.com/vexcad/fusion-library/releases/download/v1.0.0/fusion_parts_library_1_0_0.zip) here and follow [this video tutorial](https://youtu.be/ouXFKM68MGk).

***

### How do I install the add-in?
The add-in is not needed for the Library to work, but it is highly suggested for your ease of use.  [Download the add-in](https://github.com/vexcad/fusion-library/releases/download/v1.0.0/fusion_addin_1_0_0.zip) here and follow [this written tutorial](https://tapnair.github.io/installation.html).

***

### How do I use the add-in?
With any supported part, if you select it and go to the `VEX CAD LIBRARY` tab in your ribbon, you can select the `MODIFY` tool.  You will be prompted with modifiers for that part.  A C-Channel will give you the option to change its length, while a 60 tooth high strength gear will let you change inserts.  There is a full list of parametric parts in the VEX Forum post here.  

***

### Why are there little dots all over my parts?
The dots are called `Sketch Points`.  These can be used for shortcuts to joining metal together. 

When joining two parts, left-click your first Sketch Point, followed by a shift left click of the second Sketch Point.  Then press `J` to activate the joint tool.  If you start a joint before selecting the Sketch Points, your computer will cry. 

***

### Why are there some purple dots on my C-Channels?
When modifying C-Channel lengths, the purple dots will not get cut.  When you’re CADing, you can put the purple dots facing the back of your robot so you can modify the lengths while you CAD.  

***

### Can I link the new `Modify Part` tool to a keyboard shortcut?
Go to the `VEX CAD LIBRARY` tab in your ribbon, click the `MODIFY` dropdown, click the 3 dots in the on the right side, and then click `Change Keyboard Shortcut…`.

***

###  My c-channel and sketch points are in different places??
You used the Move tool on bodies. Make sure to select the entire component before moving, or select `Components` in the `Move Object` dropdown.

***

### Can I turn off design history?
<ins>No</ins>. If you do all of the parametric parts will break, even if the design history is turned back on.

***

### Why doesn’t 3 wide or U channel work? 
To fix it, expand its group in the timeline and `Unsuppress` the `Split Body` feature. If editing the part design itself, there isn't a group. (u-channel also is only 20 holes long even though the add-in allows it to be set longer).

***

### Why don't the inserts move with the HS 30T Sprocket?? 
The part is missing a rigid group. To fix it, select the base component and use the `Ridgid Group` tool.

***

### It’s not letting me drag new parts in?
Before Fusion allows you to import any parts, you need to have a saved file. (do not open a part file from the library and try to import other parts inside of it)

***

### I get an error when I try to mirror parts?
Currently, the mirror tool does not work with parametric parts.

***

### Why do I get an `invalid argument index` error with when using the `Modify Part` tool?
This is a harmless error that can be ignored. Fusion 360 version 2.0.8950 introduced a bug that causes it to try to preview the change before a part is selected.