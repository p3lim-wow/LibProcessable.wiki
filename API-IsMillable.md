# IsMillable
`isMillable, skillRequired, skillLevel, mortarItemID = LibProcessable:IsMillable(itemID[, ignoreMortar])`

### Arguments
1. `itemID` - number: the item ID of the herb to query.
2. `ignoreMortar` - bool: _true_ to ignore the [Draenic Mortar](http://www.wowhead.com/item=114942).

### Returns
1. `isMillable` - bool: _true_ if millable, _false_ if not.
2. `skillRequired` - number: Inscription skill level required to mill the item.
3. `skillLevel` - number: player's current skill in Inscription.
4. `mortarItemID` - number: itemID for the [Draenic Mortar](http://www.wowhead.com/item=114942).