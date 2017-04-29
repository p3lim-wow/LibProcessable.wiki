# IsOpenable
`isOpenable, skillRequired, professionData = LibProcessable:IsOpenableProfession(itemID)`

### Arguments
1. `itemID` - number: the item ID of the lockbox/junkbox to query.

### Returns
1. `isOpenable` - bool: _true_ if openable, _false_ if not.
2. `skillRequired` - number: Lock picking skill level required to open the item.
3. `professionData` - table: data containing information for the profession:

`professionData`:
- `skillID`: - number: spellID for the profession.
- `itemID`: - number: itemID for the item needed to open the lockbox/junkbox.
- `skillRequired`: - number: profession skill level required to use the unlocking item.
- `skillLevel`: - number: current profession skill level.
- `opensLevel`: - number: max level the item can open lockboxes for.

# Notes
Only supports Blacksmithing and Jewelcrafting unlocking items