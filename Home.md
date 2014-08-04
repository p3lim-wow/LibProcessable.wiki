LibProcessable is a World of Warcraft addon library that provides information about whether an item is processable by a profession or not.

"Processable" is not a term used in the game itself, but think of it as when one item can be used by a profession to turn it in to something useful for said profession, like milling herbs, prospecting ores, disenchanting items or even opening lockboxes.

===

### Usage

You initiate it through LibStub, like so:

`local LibProcessable = LibStub("LibProcessable")`

The following API methods are available:
* IsMillable
* IsProspectable
* IsDisenchantable
* IsOpenable