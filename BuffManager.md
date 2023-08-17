# Global: No

## Functions

```cpp
bool HasBuff(int16_t buffId);
std::vector<ClientBuff> GetClientBuffs();
```

# BuffManager:HasBuff(buffId)

Returns true if your local actor has that buff, or false if not.

# BuffManager:GetClientBuffs()

Returns a std::vector of [ClientBuff](https://github.com/Darkdoom22/kkLibs/wiki/ClientBuff) entries.