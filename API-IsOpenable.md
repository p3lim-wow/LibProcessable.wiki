# IsOpenable
`isOpenable, keyID = LibProcessable:IsOpenable(itemID)`

### Arguments
1. `itemID` - number: the item ID of the lockbox/junkbox to query.

### Returns
1. `isOpenable` - bool: _true_ if openable, _false_ if not.
2. `keyID` - number: itemID for a skeleton key in the inventory that suits for opening queried lockbox, should the player be a blacksmith.

## Note:
This will query first to see if the player is a Rogue, if not, see if he is a blacksmith and have suitable skeleton keys already made.