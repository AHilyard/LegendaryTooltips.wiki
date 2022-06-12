### Legendary Tooltips Configuration Instructions


By default, this mod does not apply special borders to most items.  It was designed to work well with mod packs where the available selection of items can vary widely, so it is up to the user or mod pack designer to customize as needed.

The first step to configuring the mod is to find the config file, which is located in your minecraft "config" directory, which is next to the "mods" directory where you've installed Legendary Tooltips.  Within this folder you will find a file with "legendary-tooltips" in the name, though the exact filename will depend on what version of minecraft and what modloader (forge or fabric) you are using.
You will need to use a text editor to modify this file--if you don't know what to use, Notepad is included on Windows and works well.  Open the file with your text editor and then read the following section to understand how to configure:

There are many options available for setting up which custom borders (also called frames) apply to which items.  Follow these steps:
  1. Decide which items you want to have custom borders, and which borders.  Note that each custom border has a number associated with it (starting at 0).
  2. For each custom border you want to use, fill out the associated list in the "definitions" section.  This will be filled out with a list of "selectors", each of which tell the mod what items have that border.  A selector generally has a special symbol followed by text.  See the selector reference below for information on all supported selectors.
  3. Selectors for borders are checked in the order provided in the "priorities" section.  Once a match is found, that border is displayed.
     For example, if border 0 had the selector "%Diamond" and border 1 had the selector "diamond_sword", they would both match for diamond swords.
     In this case, whichever border number came first in the priority list would be the border that would get drawn in-game.
  4. Optionally, border colors associated with custom borders can be set in the "colors" section.  The start color is the color at the top of the tooltip, and the end color is the bottom, with a smooth transition between.  Please read the information above the color section for specifics.

***

### Selector Reference
* Item name - Use item name for vanilla items or include mod name for modded items.  Matches only the item(s) with this exact internal name.

  Examples: "minecraft:stick", "iron_ore"
* Tag - $ followed by tag name.  Matches all items with the specified tag.

  Examples: "$forge:stone" or "$planks"
* Mod name - @ followed by mod identifier.  Matches all items from the specified mod.

  Examples: "@spoiledeggs"
* Rarity - ! followed by item's rarity.  This is ONLY vanilla rarities.  Matches all items with the specified rarity.

  Examples: "!uncommon", "!rare", "!epic"
* Item name color - # followed by color hex code, the hex code must match exactly.  Matches all items where the tooltip's first line (usually the item name) has the specified color.

  Examples: "#23F632"
* Display name - % followed by any text.  Will match any item with this text in its tooltip display name.  Matches all items where the tooltip's first line contains the specified text.  This is case-sensitive.

  Examples: "%Uncommon"
* Tooltip text - ^ followed by any text.  Will match any item with this text anywhere in the tooltip text (besides the name).  Matches all items where the tooltip's text (not including the first line) contains the specified text.  This is case-sensitive.

  Examples: "^Legendary"
* NBT tag - & followed by tag name and optional comparator (=, >, <, or !=) and value, in the format <tag><comparator><value> or just <tag>.  Matches all items that have NBT tags that match the specified name and/or value comparison.

  Examples: "&Damage=0", "&Tier>1", "&Broken", "&map!=128"
