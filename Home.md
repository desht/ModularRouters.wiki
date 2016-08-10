# ModularRouters Wiki

## Overview

Welcome to Modular Routers!  This is a low-tech, but (hopefully) situationally very useful mod for moving items around in various ways.  With a single block (the Item Router) and one or more plug-in modules, you can pull items from an inventory, send them to other inventories near & far, place items as blocks, break blocks, drop items into the world, and more.  Think of the Item Router like a super-configurable Hopper on steroids...

## The Item Router

_TODO: image of item router + GUI_

The Item Router is the centre of the mod: it has a single buffer slot for items, nine module slots, and four upgrade slots.  You can right-click an Item Router to open its GUI.

### The Buffer

The Item Router has a single-slot buffer for items.  Why only a single slot?  The router is intended to move items around, not store them.  However, if you want to use it as a 1-slot chest, you can; its inventory is fully accessible by vanilla hoppers and any other mods piping systems.

But to properly use a router, you need...

## Modules

Modules actually define what a router does.  An Item Router can have up to nine modules installed, and every router tick (which is 20 server ticks or one second by default, but see Speed Upgrades), it executes each installed module in order, from the leftmost to the rightmost.

There are XXX different modules, each of which operates on the router's buffer in a specific way.  All modules have a common configuration interface, which can be accessed by right-clicking with the module in hand, or by pressing the 'C' key (configurable) while the mouse is over an installed module in the router's GUI.

By default, a module operates on a single item at a time, but this can be increased with one or more Stack Upgrades.

_TODO annotated image of module GUI_

1. The filter.  All modules have a 9-slot filter interface where you can add ghost items.  The module will _only_ operate on items which match items in the filter.

2. Whitelist/Blacklist toggle.  Default is an empty Blacklist which means "allow everything".  An empty Whitelist means "deny everything".  

3. Match/Ignore Metadata.  This allows matching or ignoring of items' damage values; either the damage on a item with durability, or the metadata on items such as wool.  Example: if you select Ignore Metadata and put wool in the filter, the module will work on wool of _any_ colour.

4. Match/Ignore NBT.  This allows matching or ignoring of items' extended NBT data, e.g. enchantment data, or mod-specific extended data.

5. Use/Ignore Oredict.  This allows for oredict-based matching.  Vanilla example: all music discs have an Oredict equivalence.  If you enable oredict matching and put any music disc in the filter, _all_ music discs will be matched by this module.

6. Termination.  If Termination is **ON**, and this module succeeds in processing an item, no more modules will be executed on this router tick.  Example: say the first module in the router is set to match Stone, and the second module is set to match anything - if there's a stack of Stone in the router, and you want it all to be processed by the first module (e.g. send it all in a certain direction), you would enable Termination on the first module, so as soon as the router finds a match, it stops there.

7. Direction.  Most modules need a direction to operate in; e.g. to know where to send an item, which block to break, where to place a block...  The default direction is "None", and in most cases a module with a direction of None will not do anything, so you will need to explicitly configure a direction here.  Directions are always relative to the router's facing (except that a router only faces horizontally so Up and Down are always absolute).

### ![](https://github.com/desht/ModularRouters/blob/master/src/main/resources/assets/modularrouters/textures/items/breakerModule.png) Breaker Module

This module tries to break a block, adjacent to the router in the module's configured direction.  Most blocks are breakable, although anything with an unbreakable hardness (e.g. vanilla Bedrock or End Portal) can not be broken, nor can any fluid blocks.  If the block is broken, its primary drop(s) will be pulled into the item router's buffer.

* If there's already something else in the buffer, or the buffer is full, the block will _not_ be broken.
* If breaking the block has more than one drop (e.g. mature wheat drops both wheat and seeds), only the first drop will be pulled into the buffer.  In this case, you might also want a Vacuum Module to pull in the extra drops.

### ![](https://github.com/desht/ModularRouters/blob/master/src/main/resources/assets/modularrouters/textures/items/dropperModule.png) Dropper Module

This module tries to drop an item from the router's buffer as an item entity in the world.  The drop will be adjacent to the router in the module's configured direction.  The item entity will be placed with a zero velocity, unlike a vanilla Dropper.

### ![](https://github.com/desht/ModularRouters/blob/master/src/main/resources/assets/modularrouters/textures/items/placerModule.png) Placer Module

This module tries to place an item from the router's buffer as a block, adjacent to the router in the module's configured direction.  If the item isn't a block or the destination block is obstructed, nothing will be done.

Fluid blocks will be replaced, as will replaceable blocks such as tall grass.

### ![](https://github.com/desht/ModularRouters/blob/master/src/main/resources/assets/modularrouters/textures/items/pullerModule.png) Puller Module

This module tries to pull the first eligible item from the inventory in its configured direction, into the router's buffer.  If the buffer is full or contains something else, nothing will be pulled.

###