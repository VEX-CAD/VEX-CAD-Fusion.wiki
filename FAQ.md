|[Discord](https://discord.gg/BKV3DJm)|[VEX Forum](https://www.vexforum.com/t/vex-cad-fusion-360-parts-library-release-log/83263)|[Latest Release](https://github.com/vexcad/fusion-library/releases/latest/)|
|---|---|---|

Everything under [Global](https://www.notion.so/Fusion-FAQ-New-50903851749a4d308f128126521e5d60#88f55f5ca57044139eccaa2042288d9e) applies to versions of the library. Anything after that is [**VERSION SPECIFIC.**](#version-specific)

Feel free to ask us questions in [#help](https://discord.com/channels/703422250212261939/703424254506565712) on the [VEX CAD Discord](https://discord.gg/BKV3DJm) after reading all [Global](#global) and [Version Specific](#version-specific) questions for the version you are using.

## **Global**


<details>

<summary><b>How do I download Autodesk Fusion 360 for free?</b></summary>

> [Follow this link for a free educational license](https://www.autodesk.com/products/fusion-360/students-teachers-educators). You may have to confirm your enrollment at a school with a document of some sort.

</details>

## Version Specific

### **v1.0.0**

<details>

<summary><b>How do I install the Library?</b></summary>

> [Download the Library](https://github.com/vexcad/fusion-library/releases/download/v1.0.0/fusion_parts_library_1_0_0.zip) here and follow [this video tutorial](https://youtu.be/ouXFKM68MGk).
> Alternatively, you can find the latest release on our [GitHub](https://github.com/veQxcad/fusion-library/releases/latest).

</details>
<details>

<summary><b>How do I install the add-in?</b></summary>

> The add-in is not *needed* for the Library to work, but it is highly suggested for your ease of use. [Download the add-in](https://github.com/vexcad/fusion-library/releases/download/v1.0.0/fusion_addin_1_0_0.zip) here and follow [this written tutorial](https://tapnair.github.io/installation.html).
> Alternatively, you can find the latest release on our [GitHub](https://github.com/vexcad/fusion-library/releases/latest).

</details>
<details>

<summary><b>How do I use the add-in?</b></summary>

> With any supported part, if you select it and go to the VEX CAD LIBRARY tab in your ribbon, you can select the MODIFY tool. You will be prompted with modifiers for that part. A C-Channel will give you the option to change its length, while a 60 tooth high strength gear will let you change inserts. 

</details>
<details>

<summary><b>Why are there little dots all over my parts?</b></summary>

> The dots are called Sketch Points. These can be used for shortcuts to joining metal together.
> When joining two parts, left-click your first Sketch Point, followed by a shift left click of the second Sketch Point. Then press J to activate the Joint tool. If you start a joint before selecting the Sketch Points, your computer will cry.

</details>
<details>

<summary><b>Why are there some purple dots on my C-Channels?</b></summary>

> When modifying C-Channel lengths, the purple dots will not get cut off. When you’re CADing, you can put the purple dots facing the back of your robot so you can modify the lengths while you CAD.

</details>
<details>

<summary><b>Can I link the new Modify Part tool to a keyboard shortcut?</b></summary>

> Go to the VEX CAD LIBRARY tab in your ribbon, click the MODIFY dropdown, click the 3 dots in the on the right side, and then click Change Keyboard Shortcut….

</details>
<details>

<summary><b>My c-channel and sketch points are in different places?</b></summary>

> You used the Move tool on bodies. Make sure to select the entire component before moving, or select Components in the Move Object dropdown.

</details>
<details>

<summary><b>Can I turn off design history?</b></summary>

> No. If you do all of the parametric parts will break, even if the design history is turned back on.

</details>
<details>

<summary><b>Why doesn’t 3 wide or U channel work?</b></summary>

> To fix it, expand its group in the timeline and Unsuppress the Split Body feature. If editing the part design itself, there isn't a group. (u-channel also is only 20 holes long even though the add-in allows it to be set longer).

</details>
<details>

<summary><b>Why don't the inserts move with the HS 30T Sprocket?</b></summary>

> The part is missing a rigid group. To fix it, select the base component and use the Ridgid Group tool.

</details>
<details>

<summary><b>It’s not letting me drag new parts in?</b></summary>

> Before Fusion allows you to import any parts, you need to have a saved file. (do not open a part file from the library and try to import other parts inside of it)

</details>
<details>

<summary><b>I get an error when I try to mirror parts?</b></summary>

> Currently, the mirror tool does not work with parametric parts.

</details>
<details>

<summary><b>Why do I get an invalid argument index error with when using the Modify Part tool?</b></summary>

> This is a harmless error that can be ignored. Fusion 360 version 2.0.8950 introduced a bug that causes it to try to preview the change before a part is selected.

</details>