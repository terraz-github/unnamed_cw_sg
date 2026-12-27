A mod is a folder (or a .zip) in this folder, laid out like the game. A file at data/world.json inside the mod replaces the game's data/world.json. A file the game does not have is added.
Copy a file from ..\reference\data into your mod folder (keeping the data\ path), then edit it.
Optional mod.json at the top of the mod: { "name": "", "version": "", "author": "", "description": "" }
Turn mods on and off in the game's Mods window. Restart after changes. When two mods change the same file, the one lower in the list wins.
