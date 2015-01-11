# IsOpenable
`isOpenable, skillRequired, skillLevel, skeletonKeyItemID = LibProcessable:IsOpenable(itemID[, ignoreSkeletonKeys])`

### Arguments
1. `itemID` - number: the item ID of the lockbox/junkbox to query.
2. `ignoreSkeletonKeys` - bool: _true_ to ignore checking for skeleton keys.

### Returns
1. `isOpenable` - bool: _true_ if openable, _false_ if not.
2. `skillRequired` - number: Inscription skill level required to mill the item.
3. `skillLevel` - number: player's current skill in Inscription.
4. `skeletonKeyItemID` - number: itemID for a skeleton key in the inventory that suits for opening queried lockbox, should the player be a blacksmith.

## Note:
This will query first to see if the player is a Rogue, if not, see if he is a blacksmith and have suitable skeleton keys already made.