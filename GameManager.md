# Global: Yes

## Functions

```cpp
EntityListManager* GetEntityListManager();
MovementManager* GetMovementManager();
CombatManager* GetCombatManager();
GroupManager* GetGroupManager();
PacketManager* GetPacketManager();
InventoryManager* GetInventoryManager();
KeyItemManager* GetKeyItemManager();
XiDateTimeManager* GetXiDateTimeManager();
BuffManager* GetBuffManager();
void SendCommand(const char* command);
void SetNameTableColor(uint32_t tableIndex, const sol::table& rgb); //{r=255,g=255=b=255}
PlayerInfo GetPlayerInfo();
const char* XiStrGet(tableIndex, stringIndex);
```

# GameManager:GetEntityListManager()

Returns the Entity List Manager instance.

# GameManager:GetMovementManager()

Returns the Movement Manager instance.

# GameManager:GetCombatManager()

Returns the Combat Manager instance.

# GameManager:GetGroupManager()

Returns the Group Manager instance.

# GameManager:GetPacketManager()

Returns the Packet Manager instance.

# GameManager:GetInventoryManager()

Returns the Inventory Manager instance.

# GameManager:GetKeyItemManager()

Returns the Key Item Manager instance.

# GameManager:GetXiDateTimeManager()

Returns the XiDateTime Manager instance.

# GameManager:GetBuffManager()

Returns the Buff Manager instance.

# GameManager:SendCommand(commandString)

Passes a command to FFXI's command handler.

# GameManager:SetNameTableColor(tableIndex, {r,g,b})

Updates the color in the global table FFXI pulls name colors from at the given index.

# GameManager:GetPlayerInfo()

Gets a struct with various miscellaneous player information.

# GameManager:XiStrGet(tableIndex, stringIndex)

Calls FFXI's XiStrGet function with the given arguments and returns the string that is looked up.
