# IsOpenable
`isOpenable, skillRequired, skillLevel, professionKeyItemID = LibProcessable:IsOpenable(itemID[, ignoreProfessionKeys])`

### Arguments
1. `itemID` - number: the item ID of the lockbox/junkbox to query.
2. `ignoreProfessionKeys` - bool: _true_ to ignore checking for profession keys (Blacksmithing/Jewelcrafting).

### Returns
1. `isOpenable` - bool: _true_ if openable, _false_ if not.
2. `skillRequired` - number: Lock picking or Blacksmithing skill level required to open the item.
3. `skillLevel` - number: player's current skill in Lock picking (or Blacksmithing/Jewelcrafting if using profession keys).
4. `professionKeyItemID` - number: itemID for a profession key in the inventory that suits for opening queried lockbox, should the player be a blacksmith and/or jewelcrafter.

## Note
This will query first to see if the player is a Rogue, if not, see if the player is a blacksmith and have suitable skeleton keys already made.