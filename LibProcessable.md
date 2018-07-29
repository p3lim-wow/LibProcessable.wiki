### LibProcessable:IsMillable(_item[, ignoreMortar]_)

Returns `true`/`false` whether the player can mill the given item, and `true`/`false` if using the [Draenic Mortar](http://www.wowhead.com/item=114942).

* `item`: item ID or link
* `ignoreMortar`: `true`/`false` if the [Draenic Mortar](http://www.wowhead.com/item=114942) should be ignored or not, if the player has one

***

### LibProcessable:IsProspectable(_item_)

Returns `true`/`false` whether the player can prospect the given item.

**NB**: Outland and Pandaria ores have actual skill level requirements which this addon does not check for.
See [issue #14](https://github.com/p3lim-wow/LibProcessable/issues/14) for more information.

* `item`: item ID or link

***

### LibProcessable:IsDisenchantable(_item_)

Returns `true`/`false` whether the player can disenchant the given item.

**NB**: Many items that are not disenchantable will still return as `true`, as the amount of such
items and the volatility of that list is too much effort to keep up to date and accurate.

* `item`: item ID or link

***

### LibProcessable:IsOpenable(_item_)

Returns `true`/`false` whether the player can open the given item with a class ability.

* `item`: item ID or link

***

### LibProcessable:IsOpenableProfession(_item_)

Returns `true`/`false` whether the player can open the given item with a profession, and the `itemID`
of the item used to open with, if any.

* `item`: item ID or link

***

### LibProcessable:HasProfession(_professionID_)

Returns `true`/`false` whether the player has the given profession.

Here's a table with the profession ID for each profession.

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

* `professionID`: a profession's ID

***

### LibProcessable.ores

Table of all ores that can be prospected by a jewelcrafter.

**NB:** Some items have specific profession skill requirements, thus the item's value is a table.

See [LibProcessable:IsProspectable()](LibProcessable#libprocessableisprospectableitem).

***

### LibProcessable.herbs

Table of all herbs that can be milled by a scribe.

See [LibProcessable:IsMillable()](LibProcessable#libprocessableismillableitemignoremortar).

***

### LibProcessable.enchantingItems

Table of special items used as part of the Enchanting profession's quest line in the Legion expansion.

See [LibProcessable:IsDisenchantable()](LibProcessable#libprocessableisdisenchantableitem).

***

### LibProcessable.containers

Table of all items that can be opened with a Rogue's _Pick Lock_ ability, or with profession keys.

The value is the required skill to open the item.

See [LibProcessable:IsOpenable()](LibProcessable#libprocessableisopenableitem) and
[LibProcessable:IsOpenableProfession()](LibProcessable#libprocessableisopenableprofessionitem).
