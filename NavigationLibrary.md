# Navigation Library

```lua
local Navigation = require("libs.Navigation")
```

# Functions

# Navigation:TryLoadMesh()

Loads a mesh for the current zone if necessary.  Maintains a state of last and current zone, so you can simply call on either Zone Change or in your render loop.

# Navigation:FindPath(destination)

```lua 
local findPath = Navigation:FindPath(closestMob:Position())
```

Attempts to find a path to the target location, returns the length of the waypoints found.  Maintains a state of the last recalculation time and will update the internal path state accordingly when appropriate, so you can simply call in your render/automation loop.

# Navigation:MoveToBestWaypoint()

Attempts to move your actor to the next waypoint in the current state's waypoints.

# Navigation:DrawWaypointsWS()

Will draw the current path as a series of lines with text for each waypoint in world space.  Call from your addon's render loop only. 
```lua
kkAddon["present"] = function()
   Navigation:DrawWaypointsWS()
end
```