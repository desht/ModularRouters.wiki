# ModularRouters Wiki

## Table of Contents

- [ModularRouters Wiki](#modularrouters-wiki)
  * [Overview](#overview)
  * [The Item Router](#the-item-router)
    + [The Buffer](#the-buffer)
    + [Redstone Mode](#redstone-mode)
    + [Eco Mode](#eco-mode)
  * [Modules](Modules)
    + [Breaker Module](Modules#breaker-module)
    + [Detector Module](Modules#detector-module)
    + [Dropper Module](Modules#dropper-module)
    + [Extruder Module](Modules#extruder-module)
    + [Flinger Module](Modules#flinger-module)
    + [Mod Sorter Module](Modules#mod-sorter-module)
    + [Placer Module](Modules#placer-module)
    + [Player Module](Modules#player-module)
    + [Puller Module](Modules#puller-module)
    + [Sender Module Mk1](Modules#sender-module-mk1)
    + [Sender Module Mk2](Modules#sender-module-mk2)
    + [Sender Module Mk3](Modules#sender-module-mk3)
    + [Sorter Module](Modules#sorter-module)
    + [Vacuum Module](Modules#vacuum-module)
    + [Void Module](Modules#void-module)
  * [Module Enhancements](Module-Enhancements)
    + [Redstone Enhancement](Module-Enhancements#redstone-enhancement)
    + [Regulator Enhancement](Module-Enhancements#regulator-enhancement)
  * [Upgrades](Upgrades)
    + [Camouflage Upgrade](Upgrades#camouflage-upgrade)
    + [Range Upgrade](Upgrades#range-upgrade)
    + [Security Upgrade](Upgrades#security-upgrade)
    + [Speed Upgrade](Upgrades#speed-upgrade)
    + [Stack Upgrade](Upgrades#stack-upgrade)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Overview

Welcome to Modular Routers!  This is a low-tech, but (hopefully) situationally very useful mod for moving items around in various ways.  With a single block - the Item Router - and one or more plug-in modules, you can pull items from an inventory (including modded inventories like Storage Drawers), send them to other inventories near & far, place items as blocks, break blocks, drop items into the world, and more.  Think of the Item Router like a super-configurable Hopper on steroids...

This mod is for Minecraft 1.10.2 only.  It _might_ work on 1.9.4 but no support will be given here.  It will _not_ work (and will not be ported to) any earlier Minecraft version.

## The Item Router

![Item Router will Puller and Dropper modules installed](https://github.com/desht/ModularRouters/blob/master/images/router_gui.png)

The Item Router is the centre of the system: it has a single buffer slot for items, nine module slots, and four upgrade slots.  You can right-click an Item Router to open its GUI.

### The Buffer

The Item Router has a single-slot buffer for items.  Why only a single slot?  The router is intended to move items around, not store them.  However, if you want to use it as a 1-slot chest, you can; its inventory is fully accessible by vanilla hoppers and any other mods piping systems.

But to properly use a router, you need [Modules](https://github.com/desht/ModularRouters/wiki#modules).

### Redstone Mode

The button in the top right of the GUI allows redstone behaviour to be configured, and has a tooltip indicating the mode:

* **Always** (default) - router will run regardless of whether or not it has a redstone signal
* **High** - router will only run if it has a redstone signal (any strength > 0)
* **Low** - router will only run if it has _no_ redstone signal
* **Never** - router will not run at all
* **Pulsed** - router will run _once_ on a rising redstone edge (i.e. whenever the signal strength increases).  This mode could be used to synchronise the router to a timer, for example.  Note: the router will still not be allowed to run any faster than usual - once per second without Speed Upgrades.

Click the button to cycle to the next mode, or shift-click to cycle to the previous mode.

A comparator placed against a router will measure the number of items in the buffer as a proportion of the maximum stack size, following usual vanilla comparator rules.

### Eco Mode

Next to the redstone mode button is a button with a little green leaf icon, crossed out by default.  This button lets you put the router into **Eco Mode**.  This is a CPU-saving mechanism, whereby a router in Eco Mode will slow itself down if it hasn't processed an item in a certain length of time - by default 15 seconds, but you can change that in the mod config.  Instead of running every second (or faster with Speed Upgrades), a slowed-down router will only run every 5 seconds (by default - again, configurable).  Once an item gets processed, the router will return to running at full speed.

When should you use Eco Mode?  You will see benefits when:

* The router processes items infrequently.
* The router has modules which need to do a lot of work (in particular scanning large inventories).  Good examples here are a Puller Module pulling from a big chest like an Actually Additions crate, or a Sorter Module sorting into a big inventory.
* You don't need super-fast response times.  E.g. a Player Module extracting ores from a player's inventory is probably fine if it only checks every 5 seconds instead of every second.
* You're playing multiplayer.  It doesn't hurt to use Eco Mode in singleplayer, but it's less important. 

You don't _need_ to use Eco Mode at all, but applied judiciously, it can help reduce CPU load on busy servers, making for a better experience for everyone.

