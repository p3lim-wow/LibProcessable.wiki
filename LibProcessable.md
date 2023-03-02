### LibProcessable:IsMillable(_item[, ignoreMortar]_)

Returns whether the player can mill the given item.

**Arguments:**
* `item`: item ID or link
* `ignoreMortar`: whether the [Draenic Mortar](http://www.wowhead.com/item=114942) should be ignored or not _(boolean, optional)_

**Return values:**
* `isMillable`: Whether or not the player can mill the given item _(boolean)_
* `millingSpellID`: ItemID of the Draenic Mortar if used, otherwise spellID to use to mill the given item _(number|nil)_
* `useDraenicMortar`: Whether or not a Draenic Mortar could be used

**Notes**:
* since Dragonflight it's required to use the tradeskill API to mill, e.g:
    `C_TradeSkillUI.CraftSalvage(millingSpellID, numCasts, ItemLocation)`

***

### LibProcessable:IsProspectable(_item_)

Returns whether the player can prospect the given item.

**Arguments:**
* `item`: item ID or link

**Return values:**
* `isProspectable`: Whether or not the player can prospect the given item _(boolean)_
* `prospectingSpellID`: SpellID that needs to be used to prospect the given item _(number|nil)_

**Notes**:
* since Dragonflight it's required to use the tradeskill API to prospect, e.g:
    `C_TradeSkillUI.CraftSalvage(prospectingSpellID, numCasts, ItemLocation)`

***

### LibProcessable:IsDisenchantable(_item_)

Returns whether the player can disenchant the given item.

**Arguments:**
* `item`: item ID or link

**Return values:**
* `isDisenchantable`: Whether or not the player can disenchant the given item _(boolean)_

**Notes**:
* Many items that are not disenchantable will still return as `true`
   * These items are hard to keep track of since they're not flagged in any known database, and thus hard to keep track of

***

### LibProcessable:IsScrappable(_item_)

Returns whether the player can scrap the given item.

**Arguments:**
* `item`: item ID or link

**Return values:**
* `isScrappable`: Whether or not the player can scrap the given item _(boolean)_
* `scrappingSpellID`: SpellID that needs to be used to scrap the given item _(number|nil)_

**Notes**:
* it's required to use the tradeskill API to scrap items, e.g:
    `C_TradeSkillUI.CraftSalvage(scrappingSpellID, numCasts, ItemLocation)`

***

### LibProcessable:IsOpenable(_item_)

Returns whether the player can open the given item with a class/racial ability.

**Arguments:**
* `item`: item ID or link

**Return values:**
* `isOpenable`: Whether or not the player can open the given item _(boolean)_
* `spellID`:    SpellID of the spell that can be used to open the given item _(number)_

***

### LibProcessable:IsOpenableProfession(_item_)

Returns the profession data if the given item can be opened by a profession item that the player
posesses.

**Arguments:**
* `item`: item ID or link

**Return values:**
* `isOpenable`:           Whether or not the player can open the given item _(boolean)_
* `requiredRank`:         The skill level required in the profession _(number)_
* `professionID`:         The profession ID _(number)_
* `expansionID`:          The associated expansion with the profession _(number/nil)_
* `professionItem`:       The itemID for the unlocking item _(number)_

***

### LibProcessable:HasProfession(_professionID_)

Returns whether the player has the given profession.

Here's a table with the profession ID for each profession.  
Source: <https://wowpedia.fandom.com/wiki/TradeSkillLineID>

| Profession Name | Profession ID |
|-----------------|:--------------|
| Alchemy         | 171           |
| Blacksmithing   | 164           |
| Enchanting      | 333           |
| Engineering     | 202           |
| Herbalism       | 182           |
| Inscription     | 773           |
| Jewelcrafting   | 755           |
| Leatherworking  | 165           |
| Mining          | 186           |
| Skinning        | 393           |
| Tailoring       | 197           |

**Arguments:**
* `professionID`: The profession ID

**Return values:**
* `hasProfession`: Whether or not the player has the profession _(boolean)_

***

### LibProcessable:GetProfessionCategories(_professionID_)

Returns data of all category IDs for a given (valid) profession, indexed by the expansionID level index.

**Arguments:**
* `professionID`: The profession ID _(number)_

**Return values:**
* `categories`: Profession categories _(table)_

***

### LibProcessable:GetProfessionSkillLines(_professionID_)

Returns data of all skill lines for a given (valid) profession, indexed by the expansion level index.

**Arguments:**
* `professionID`: The profession ID _(number)_

**Return values:**
* `skillLines`: Profession skill lines _(table)_
