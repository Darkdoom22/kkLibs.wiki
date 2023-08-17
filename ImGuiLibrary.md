# ImGui Library 

All ImGui methods must be called from within your addon's D3D8::present event handler.
```lua
kkAddon["present"] = function() end
```

```lua
local ImGui = require("libs.imgui")
```

# Enumerations

### Window Flags

```lua
ImGui["Enums"]["WindowFlags"] = {
        ["None"] = 0,
        ["NoTitleBar"] = 1,
        ["NoResize"] = 2,
        ["NoMove"] = 4,
        ["NoScrollbar"] = 8,
        ["NoScrollWithMouse"] = 16,
        ["NoCollapse"] = 32,
        ["AlwaysAutoResize"] = 64,
        ["NoBackground"] = 128,
        ["NoSavedSettings"] = 256,
        ["NoMouseInptus"] = 512,
        ["MenuBar"] = 1024,
        ["HorizontalScrollBar"] = 2048,
        ["NoFocusOnAppearing"] = 4096,
        ["NoBringToFrontOnFocus"] = 8192,
        ["AlwaysVerticalScrollbar"] = 16384,
        ["AlwaysHorizontalScrollbar"] = 32768,
        ["AlwaysUseWindowPadding"] = 65536,
        ["NoNavInputs"] = 262144,
        ["NoNavFocus"] =  524288,
        ["UnsavedDocument"] = 1048576,
        ["NoNav"] = 786432,
        ["NoDecoration"] = 43,
        ["NoInputs"] = 786944,
    },
```

# Functions
([arg] = optional)

### ImGui:Begin(name, [open] = true, [flags] = self.Enums.WindowFlags.None)

Tells ImGui to start a new window with `name`, optionally tells ImGui whether this window should be open and what special flags should be applied to it.

Returns `true` if the window is open, `false` otherwise.

### ImGui:End()

Should accompany any call of ImGui:Begin to denote the end of that window.

### ImGui:SetNextWindowPos(x, y, [cond] = self.Enums.Condition.None, [worldSpace] = false, [z] = nil)

Tells ImGui to set the position of the next created window to `x, y`.  Optionally, you may set the Condition for when to set this window's position.  Optionally, you may request to position this window in World Space by passing `worldSpace` = `true`, and 3 dimensional world coordinates -- pass x and y for the first two arguments, and z for the optional last argument. Otherwise, the window will be positioned in Screen Space where x and y are screen coordinates.

### ImGui:SetNextWindowSize(width, height, <cond> = self.Enums.Condition.None)

Tells ImGui to set the size of the next window to `width, height`.  Optionally, you may set the Condition for when to set this window's size.

### ImGui:SetNextWindowBgAlpha(alpha)

Tells ImGui to set the alpha (transparency) value for the next window.

### ImGui:Separator()

Tells ImGui to draw a separator line on the current window.

### ImGui:SameLine([offsetFromStart] = 0, [spacing] = 1)

Tells ImGui to draw the next item on the same line.  Optionally, how far from the start of the line the next item should be offset.  Optionally, the spacing to use.

### ImGui:NewLine()

//todo

### ImGui:Spacing()

//todo

### ImGui:Dummy(width, height)

Tells ImGui to create a dummy element with `width, height` dimensions.

### ImGui:Indent([by] = 0)

Tells ImGui to indent the next item by `by`.

### ImGui:UnIndent([by] = 0)

Tells ImGui to unindent the next item by `by`.

### ImGui:BeginGroup()

Tells ImGui to start a new group in the current window.

### ImGui:EndGroup()

Tells ImGui to end the current group, should accompany every call of `ImGui:BeginGroup()`

### ImGui:TextUnformatted(text)

Tells ImGui to draw text in the current window without formatting.

### ImGui:Text(text)

Tells ImGui to draw text in the current window.

### ImGui:TextColored(text, {color})

Tells ImGui to draw text with `color`, where color is an table containing `{1=r, 2=g, 3=b}`

### ImGui:TextDisabled(text)

Tells ImGui to draw grayed out text.

### ImGui:TextWrapped(text)

Tells ImGui to draw text with wrapping.

### ImGui:LabelText(label, text)

//todo

### ImGui:BulletText(text)

Tells ImGui to draw bulleted text.

### ImGui:Button(text, [width] = 0, [height] = 0, [size] = 0)

Tells ImGui to draw a button with `text`.  Optionally, you may set the dimensions of the button.

Returns `true` if the button is clicked.

### ImGui:SmallButton(text)

Tells ImGui to draw a small button with `text`. 

Returns `true` if the button is clicked.

### ImGui:ArrowButton(text, direction)

Tells ImGui to draw a button with `text` and an arrow pointing `direction` where direction is `ImGui.Enums.Direction`.

Returns `true` if the button is clicked.

### ImGui:Checkbox(label, value)

Tells ImGui to draw a Checkbox with `label`, where `value` is the current checked state.

Returns `true` if the box is checked, `false` otherwise.

### ImGui:RadioButton(label, active)

Tells ImGui to draw a Radio Button with `label`, where `active` is the current activation state.

Returns `true` if the button is activated, `false` otherwise.

### ImGui:ProgressBar(fraction, [width] = 0, [height] = 0)

Tells ImGui to draw a Progress Bar with the progress set to `fraction`.  Optionally, you may set the dimensions of the bar.

### ImGui:Bullet()

Tells ImGui to draw a bullet point.

### ImGui:BeginCombo(label, previewValue)

Tells ImGui to begin a ComboBox with `label`, and an initial preview value of `previewValue`.

### ImGui:EndCombo()

Tells ImGui to end the current ComboBox.  Should accompany every call of `ImGui:BeginCombo()`

### ImGui:Selectable(label, selected)

//todo

### ImGui:DragFloat(label, val, val2, val3)

//todo