## Module Enhancements

Module Enhancements are a way of adding extra functionality to an individual module, generally by crafting the module with one or more extra items.  It's recommended to have a recipe display mod such as JEI installed to see what can be crafted.

### Redstone Enhancement

Normally, a module is run when the router runs, no questions asked.  However, adding the Redstone Enhancement to a module gives it individual control over when it runs based on the router's redstone signal level, and separate from any other mods in the router.

When a module has the Redstone Enhancement activated, you will see an extra button in its GUI for setting its redstone mode, the same as the button in the Item Router's GUI.  The module's tooltip text will also show the current redstone mode.

* Example: get 2 Dropper Modules, and add the Redstone Enhancement to both of them.  Configure one module to drop to the right, and on a high signal, and the other module to drop to the left, and on a low signal.  With these two modules in a router, the router will drop to the right if it has a redstone signal, and to the left if it doesn't.  Redstone-based item routing.

### Regulator Enhancement

The Regulator Enhancement allows for more precise control over how many items may be sent to or pulled from an inventory, or the router's buffer.

When a module has the Regulator Enhancement activated, you will see an extra numeric textfield in its GUI where you can configure a limit.  The module's tooltip text will also show the limit.  This limit is interpreted differently depending on the particular module:

* For the Sender Mk1/2/3 Modules and Player Module (in insert mode), the modules will only send an item to the inventory if there are fewer than the configured number of that item already in the inventory.
* For the Puller and Player Module (in extract mode), the modules will only pull an item from the inventory if there are more than the configured number of that item in the inventory.
* For the Dropper, Flinger, Placer & Void Modules, the modules will only run if there are more than the configured number of that item in the router's buffer.
* For the Breaker & Vacuum Modules, the modules will only run if there are fewer than the configured number of that item in the router's buffer.
