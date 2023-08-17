# Writing Addons

### Basic Structure

This may be subject to change in the neat future.

```lua

local kkAddon = {}
kkAddon["name"] = "yourFirstAddon"
kkAddon["version"] = "1.0"
kkAddon["author"] = "darkdoom"
kkAddon["command"] = "yfa"

local ImGui = require('libs.ImGui')

local YourAddon = {
  ["SomeNumber1"] = 1,
  ["SomeNumber2"] = 2,
}

function YourAddon:Add()
  return self["SomeNumber1"] + self["SomeNumber2"]
end

--draw an imgui window with the title "Hello :O" and the text "The sum is 3"
kkAddon["present"] = function()
  if(ImGui.Begin("Hello :O"))then
     ImGui:Text(string.format("The sum is %s", YourAddon:Add())
     ImGui:End()
  end
end

--at the very bottom of your main script file
return kkAddon
```