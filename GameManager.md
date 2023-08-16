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

This is the core class available to lua.