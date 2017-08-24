## Contents

* [Fast Pickup Augment](Module-Augments#fast-pickup-augment)
* [Pickup Delay Augment](Module-Augments#pickup-delay-augment)
* [Range Down Augment](Module-Augments#range-down-augment)
* [Range Up Augment](Module-Augments#range-up-augment)
* [Redstone Augment](Module-Augments#redstone-augment)
* [Regulator Augment](Module-Augments#regulator-augment)
* [Stack Augment](Module-Augments#stack-augment)
* [XP Vacuum Augment](Module-Augments#xp-vacuum-augment)

## Overview

Augments are craftable items which can be inserted into (and removed from) [modules](Modules).  Augments were introduced in v3.0.0 of the mod, and replace the older [module enhancement system](Module-Enhancements).  Modules have slots for up to four augments (although some augments stack, and multiple augments can be placed in one slot).

### Fast Pickup Augment

This augment can only be added to the [Vacuum Module](Modules#vacuum-module).  It allows the Vacuum Module to ignore the normal pickup delay on dropped items - 40 ticks for items dropped by players, and 10 ticks for items dropped by other mean (e.g. sheep shearing) - and pick up items as soon as it sees them.  

### Pickup Delay Augment

This augment can only be added to the [Dropper](Modules#dropper-module) and [Flinger](Modules#flinger-module) modules.  It can be stacked; each augment added will increase the pickup delay on dropped/flung items by 10 ticks (0.5 sec).  This can be useful if you don't want players accidentally picking up nearby dropped items, for example.
