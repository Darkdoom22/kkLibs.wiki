# Global: No

## Functions

```cpp
ILuaEntity FindClosest(const char* name);
ILuaEntity ByName(const char* name);
ILuaEntity ByIndex(const uint32_t index);
ILuaEntity ById(const uint32_t Id);
```

# EntityListManager:FindClosest(name)

Attempts to find and return the closest valid entity with that name.

# EntityListManager:ByName(name)

Attempts to find and return the first entity in the Entity List with that name.

# EntityListManager:ByIndex(index)

Attempts to find and return the entity with that index. Prefer this over ById and ByName if possible.

# EntityListManager:ById(id)

Attempts to find and return the entity with that id.