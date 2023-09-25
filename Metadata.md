# Metadata

All code example shown above are not using any metadata to make names and other GUI information comfortable to human readers. Names are limited to the naming convention of C# (.net) and cannot contain spaces or special characters. Also icons and other descriptive information are kept very simple if you do not annotate your code with metadata. To do so, Vx uses `Attributes` to decorate your class, methods, fields, etc.

There are different groups of metadata attributes available:
* for nodes (classes)
* for single members
* for multiple members
* for enum fields/values

Attributes for members are mostly defined at class definition, because Vx-members definitions appear at multiple locations in the code (e.g. multiple validation functions). To get the best overview about metadata they are mostly defined at the top of the class:

```c#

[VxToolBox("String Splitter VX", "Glare", "Split", "This node splits a text string into text fragments which can be accessed by their index.", false)]
[VxIcon("NodeIcons.Logic.Expressions")]
[VxCategories("Text", "Separator", "Output")]
[VxCategory("Text", "Input", "Current", "RemoveEmptyItems")]
[VxCategory("Separator", "Custom", "Lines", "Tabs")]
[VxCategory("Output", "Items", "Count", "IsNullOrWhitespace", "Item")]
[VxDefaultValue("", "Input", "Custom")]
[VxDefaultValue(0, "Current")]
[VxDefaultValue(false, "RemoveEmptyItems", "Tabs")]
[VxDefaultValue(true, "Lines")]
public class VX_TEXT_SPLITTER : VxContentNode
{
    ....

```

## Node Icon

`VxIconAttribute` is used at class level and assigns an icon resource to be displayed as node icon. 
* **Name** The full qualified name of the embedded resource within your vx-assembly
* **Index** Index of the icon. See below...

Add an image resource to your project and select `Embedded Resource` for this item. Please note that the `Default Namespace` and any subfolders are included in the full qualified name of the resource! 

* A project with default namespace `MyCompany.MyProject`
* and a sub folder `Icons`
* and a resource with the name `MyRandomGenerator.png`

...will result in a full qualified name of 

`
"MyCompany.MyProject.Icons.MyRandomGenerator.png"
`

Icons for Nodes must be
* 32 x 32 pixels
* alpha channel is supported
* standard, simple image formats: PNG, JPG, BMP
* simple SVG is also supported, while signal colors `Magenta (#FFFF00FF)` and `Cyan (#FF00FFFF)` are replaced by the Skin-Color (dark and light) from Ventuz. Please note that not all SVG feature are supported. Text for example should always be converted into curves, because the used font may not be available on the target system. As well pixel based images for fill-patters may be rasterized wrong. The Ventuz SVG Node uses the same rasterizer - a good way to test if your SVG is compatible.

The optional `Index` allows you to assign multiple icons for a single class. Vx Nodes can decide which icon to use by implementing `IIconIndex`. See [Icon Index](#icon-index)

## Node Toolbox
`VxToolBoxAttribute` can set some information how a Vx Node appears in the Toolbox:
* **Name** overrides the class name which is used by default.
* **Category** the Toolbox-Tab or Category the node appears in
* **DefaultName** the name of the node if an instance is created. If the name contains a "*" it will be replaced by an unique count. A DefaultName of `"Node*"` would procude names like this `"Node1"`, `"Node2"`, `"Node3"`, ...
* **Description** A short description that is displayed in the Toolbox when hovering or in the dynamic help bar (bottom of Designer, Shift-F1)
* **Small** Only applicable for Content Nodes. New instances are displayed only half the size and name is not rendered.

## Node Dynamic Icon
`VxDynamicIconAttribute` can be used to specify the name of a `IText`, a `IMesh` or a `ITexture` input/output property. Ventuz will render a preview icon of this resource to be displayed.
* **Member** the property name of the resource

## Node Initial Outputs
`VxInitialOutputsAttribute` can be used on Node of type `VxHierarchyNode` and defines the number of outputs this node should initially have and how they are named. If this attribute is not present, a single output is created. An empty array will result in a node without any outputs.
* **InitialOutputNames** array of names to define number and names of output a Vx Hierarchy Node initially has.

## Node Help Url

Assign one or more `VxHelpUrlAttribute` to a vx-node class to specify help content. If the user presses the F1 key this Urls are shown in the popup. 
* **Url** that point to the help content:
    * Online Url, like `https://www.ventuz.com`
    * Local path, like `c:\TEMP\readme.txt`
    * Relative path, like `help\readme.html` (this path is expanded to the folder, where the vx-code was loaded from)
* **Description** Description of this help.
* **SystemExecution** If set to true, the resulting Url is send to the Windows-Shell, what opens the local Web-Browser for Url's. You also could execute `*.exe` files here. So please use this very carefully! 


## Member Legacy Names
`VxLegacyNamesAttribute` specifies one or more legacy names for a single member. If the Vx developer decides to rename a property, this attribute would let Ventuz know about its previous name(s). This is very important to keep scenes compatible when saved with an older version of the Vx code and the new version wants to read (import) that older scene!
* **Member** the name of the member this attribute belongs to
* **LegacyNames** list of legacy names.

***Legacy names are only used if a loaded property could not be found by its name. Therefore a cross-rename is not possible!***

## Member Label
`VxLabelAttribute` is used to rename the technical name into a human readable text. A name like 'ClearContent' can be renamed in 'Clear Content`
* **Member** the name of the member this attribute belongs to
* **Label** Text to display in GUI. (property editor)

## Members Category
`VxCategoryAttribute` defines the category (or group) of members. The Property Editor displays a folder for all members in the same Category. If this attribute is omitted the default category `Misc` is used.
* **Category** the display name of the category
* **Members** the name(s) of the member(s) this attribute belongs to

## Categories
`VxCategoriesAttribute` defines the order of all categories used in a node. If a category name has a leading "+" the category will be displayed collapsed by default.
* **Categories** list of ordered categories (leading "+" for *collapsed*, e.g. ```VxCategories("Position", "+Rotation", "+Scaling")```)

## Members Tab
'VxTabAttribute' is used to group properties under a Tab within the property editor.
* **Members** the name(s) of the member(s) this attribute belongs to
* **Tab** the display name of the tab

## Members Description
`VxDescriptionAttribute` can add a descriptive text for one or multiple members. This description is displayed when hovering over the member in the Property Editor..
* **Members** the name(s) of the member(s) this attribute belongs to
* **Description** the description text. Can be multi-line by using new-line characters `"\n"`.

## Members Default Value
`VxDefaultValueAttribute` assign default values to one or more input properties. The property editor can then reset-to-default
* **Members** the name(s) of the member(s) this attribute belongs to
* **Value** the value used as default.

***It is mandatory that the specified literal default value is of the same type as the members. For example float properties must specify their default value with the f-modifier in C#: `1.0f`. A special attribute constructor with parameters `type` and `value` can be used to call the available TypeConverters for the given `type` to convert the `value` into the actual type of the property.***

For type that can not be expressed as a constant literal (like 1.0f) you need to use the type-converter constructor of `VxDefaultValueAttribute` by specifying a constant literal (e.g. a string) that can be converted to the target type. For a `Color4b` use this:
```c#
[VxDefaultValue(typeof(Color4b), "#ff0000", "FgdColor")] // red
[VxDefaultValue(typeof(Color4b), "0, 255, 0", "BgdColor")] // green
[VxDefaultValue(typeof(Color4b), "Black", "BorderColor")] // black
```

## Members Favored
`VxFavoredAttribute` defines if the properties are 'favored'. If the Property Editor is configured to display only 'favored' properties when the node is selected in Hierarchy Editor (see option of Property Editor), see Property Editor gets less populated and improved readability.
* **Members** the name(s) of the member(s) this attribute belongs to

## Members Favored
`VxNumericAttribute` applies only to numeric properties (`float`, `int`, `double`). It defines certain options how the numeric value is displayed and edited in the Property Editor.
* **Members** the name(s) of the member(s) this attribute belongs to
* **MinValue** if specified, the minimum value 
* **MaxValue** if specified, the maximum value 
* **StepValue** if specified, the edit speed when dragged&moved by mouse
* **Unit** a string displayed after the numeric value (e.g. "px" for pixels)
* **Mode** if min and max values are specified the Property Editor can render additional graphical hint (like a bar from 0% to 100%) 
  
***The literal type of the given values must match the type of the addressed properties. For example `float` properties must use literals like this `"1000.0f"`***

## Members String
`VxStringAttribute` decorates string input properties and tells Ventuz how to use the Text Editor.
* **Members** the name(s) of the member(s) this attribute belongs to
* **Type** type of the string/text (SingleLine, MultiLine, CSharp, XML) 
* **LiveUpdate** if true, the nodes gets updated/validated on every change made in the Text Editor. Otherwise the update is done if the Text Editor loses focus.

## Members With Alpha
'VxWithAlphaAttribute' instructs the Property Editor to display also the ***A*** (alpha) value for a color. This attribute only applies to color properties.
* **Members** the name(s) of the member(s) this attribute belongs to

## Members Uri
`VxUriAttribute` applies to input properties of type `Uri` and instruct the File-Open dialog to display the right files and browse the correct data pool (e.g. *Textures* or *Data*)
* **DataPools** List of valid data pools
* **Extensions** List of file extensions

## Enum Flags
`VxFlagGroupNameAttribute` and `VxFlagGroupItemAttribute` are used to annotate custom enumerations and make these comfortable to use. Enumeration can container groups of fields. This groups may behave differently
* a group is a selection (or a sub-enumeration), or
* a group is a flags enumeration

Ventuz can combine both technologies in a single enumeration (.Net has the `[Flags]` attribute). This helps to put as much information as possible into a single enumeration.

A group is defined by a mask. This mask is the unique identifier of a group.

`VxFlagGroupNameAttribute` defines the display name of a group.
* **Mask** the bit-mask and identifier of the group
* **DisplayName** the display name of this group

`VxFlagGroupItemAttribute` must be set to ***every enum field***
* **Mask** the bit-mask and identifier of the group
* **IsEnum** indicates if this field is a flag (false) or a selection (true) within its group. It is recommended to have `IsEnum` identical to all fields within a group.
* **DisplayName** the display name of this field

Example:
```c#
[VxFlagGroupName(0x0f, "Select one or more flags")]
[VxFlagGroupName(0x30, "Select a color")]
[Flags]
public enum MyFlags
{
    // flags: IsEnum=false
    [VxFlagGroupItem(0x0f, false, DisplayName = "For A")]
    A = 1,
    [VxFlagGroupItem(0x0f, false, DisplayName = "For B")]
    B = 2,
    [VxFlagGroupItem(0x0f, false, DisplayName = "For C")]
    C = 4,
    [VxFlagGroupItem(0x0f, false, DisplayName = "For D")]
    D = 8,

    // selection: IsEnum=true
    [VxFlagGroupItem(0x30, true, DisplayName = "None")]
    N = 0x00,
    [VxFlagGroupItem(0x30, true, DisplayName = "Red")]
    R = 0x10,
    [VxFlagGroupItem(0x30, true, DisplayName = "Yellow")]
    Y = 0x20,
    [VxFlagGroupItem(0x30, true, DisplayName = "Green")]
    G = 0x30,
}
```

***If any flags are used (IsEnum=false) it is recommended to also add the `[Flags]` attribute.***