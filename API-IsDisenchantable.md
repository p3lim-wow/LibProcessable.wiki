# IsDisenchantable
`isDisenchantable, skillRequired, skillLevel = LibProcessable:IsDisenchantable(itemID[, ignoreGarrison])`

### Arguments
1. `itemID` - number: the ID of the item to query.
2. `ignoreGarrison` - bool: _true_ to ignore the [enchanter's study garrison buildings](http://www.wowhead.com/guide=2710/guide-to-the-garrison-enchanters-study).

### Returns
1. `isDisenchantable` - bool: _true_ if disenchantable, _false_ if not.
2. `skillRequired` - number: Enchanting skill level required to disenchant the item.
3. `skillLevel` - number: player's current skill in Enchanting.

## Note

This method is not always 100% accurate, it is guessing if the item is disenchantable based on the quality and if it's equippable by the player or not.
This is to avoid having to maintain a massive database of items that are either disenchantable or items that are not (whichever is the smallest), forcing this library to update very often (herbs/ores/lockboxes are usually only introduced in expansions)