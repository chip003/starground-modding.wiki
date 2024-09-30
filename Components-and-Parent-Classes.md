# Components and Parent Classes

Starground has a few different things that help a lot in creating and adding functionality to modded scenes. These are broken up into Components, and into Classes.

## Components

Components are an easy way to add specific functionality to your scenes without the hassle of inheriting tons of functions and variables from parent classes. These are all in the form of a scene that you can add as a child to your scenes.

### save_component.tscn
This component is a very simple and easy way of saving your modded buildings to a game's save. This component will automatically save the location, name, and a few other properties, any data inside of an Inventory Component, and can save custom variables as well. To save a custom variable, add it to the Variables array in the inspector panel. This should be a string of the name of your variable.

If you don't need any special variables saved however, then it's as simple as throwing it into your scene, and your done!

### inventory_component.tscn
This component is a widely used component for handling everything related to inventories. If you're adding anything into the game that can hold items or open a UI, definitely use this component.

There's quite a few settings in the inspector. Most of them should be self-explanatory, and some of them should never be modified (for internal use only). 
* Inventory Rows
> How many rows of slots an inventory will have
* Inventory Columns
> How many columns of slots an inventory will have
* Stack Size Multiplier
> Multiplies an item stack size. Setting this to 0 will only allow 1 item in any given slot.





## Classes

