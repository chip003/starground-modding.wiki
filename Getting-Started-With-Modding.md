Thanks for being interested in wanting to mod Starground!

This wiki will go over the requirements and basics of setting up your Godot project to create a mod for the game.

## Requirements
Mod projects require a few things:
* Mods need to be made inside of Godot 4.3
* Mods need to export GDScript as text (more on that in exporting)
* Mods require an info.json file. An example can be found inside of templates.

## Exporting
When you've built your mod, exporting is pretty straight forward, but there are a few things to be aware of.

First you need to build an export preset in the export tab under Project. Under scripts inside of your export preset, you need to set GDScript Export Mode to Text (easier debugging). This is so that Starground can scan your mod for malicious code.

Once your export settings are configured properly, export it as a ZIP (not a pck!). Do this by manually selecting ZIP file on the bottom right. Name your .zip, and you're good to go!

## Tips