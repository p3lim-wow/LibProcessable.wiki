### LibProcessable:IsMillable(_item[, ignoreMortar]_)

Returns `true`/`false` wether the player can open the given item with a class ability.

* `item`: item ID or link
* `ignoreMortar`: `true`/`false` if the [Draenic Mortar]() should be ignored or not, if the player has one

***

### LibProcessable:IsProspectable(_item_)

Returns `true`/`false` wether the player can prospect the given item.

* `item`: item ID or link

***

### LibProcessable:IsDisenchantable(_item_)

Returns `true`/`false` wether the player can disenchant the given item.

**NB**: Many items that are not disenchantable will still return as `true`, as the amount of such
items and the volatility of that list is too much effort to keep up to date and accurate.

* `item`: item ID or link

***

### LibProcessable:IsOpenable(_item_)

Returns `true`/`false` wether the player can open the given item with a class ability.

* `item`: item ID or link

***

### LibProcessable:IsOpenableProfession(_item_)

Returns `true`/`false` wether the player can open the given item with a profession.

* `item`: item ID or link

***

### LibProcessable:HasProfession(_professionID_)

Returns `true`/`false` wether the player has the given profession.

* `professionID`: a profession's ID (see [LibProcessable.professions](#libprocessable.professions))

***

### LibProcessable:GetProfessionSkill(_professionID, categoryID_)

Returns the current and maximum skill for a category in a profession, as well the localized category's name.

* `professionID`: a profession's ID (see [LibProcessable.professions](#libprocessable.professions))
* `categoryID`: a profession's category ID (see [LibProcessable:GetProfessionCategories(_professionID[, tableToUse]_)](#libprocessablegetprofessioncategoriesprofessionidtabletouse))

***

### LibProcessable:GetProfessionName(_professionID_)

Returns the localized name of a profession.

* `professionID`: a profession's ID (see [LibProcessable.professions](#libprocessable.professions))

***

### LibProcessable:GetProfessionCategories(_professionID[, tableToUse]_)

Returns a table of all categories for a given profession (basically [LibProcessable.professions](#libprocessableprofessions)).

* `professionID`: a profession's ID (see [LibProcessable.professions](#libprocessable.professions))
* `tableToUse`: a table to fill the data in instead of creating a new one (optional)

***

### LibProcessable:GetProfessionCategoryIDByExpansion(_professionID, expansionIndex_)

Returns the category ID for the given profession by expansion index.

* `professionID`: a profession's ID (see [LibProcessable.professions](#libprocessable.professions))
* `expansionIndex`: an expansion's index, between `1` and `GetNumExpansions()`
