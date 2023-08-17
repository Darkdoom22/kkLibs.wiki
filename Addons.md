# Writing Addons

### Basic Structure

This may be subject to change in the neat future.

```lua

local kkAddon = {}

local YourAddon = {}

kkAddon["name"] = "yourFirstAddon"
kkAddon["version"] = 1.0"
kkAddon["author"] = "uwu/darkdoom"
kkAddon["command"] = "yfa"

--at the very bottom of your main script file

function YourAddon:Add(num1, num2)
  return num1 + num2
end

return kkAddon
```