Actual guides to come soon. The [javadocs](https://claydigiorgio.github.io/EvolvioMod/) for this project are available now though.

## How do I develop a mod?

Create a new top-level package and write implementations of any of the modAPI interfaces you choose. Once you compile your code, others can install your mod simply by dropping a folder with your .class files into the "mods/" folder.

## FAQs

**My mod breaks things?**

Make sure that all of the classes in your mod that implement a modAPI interface have a default (no parameter) constructor. The ModLoader relies on the assumption that all mod files implementations of modAPI interfaces have a default constructor.

## Notes

Only one implementation of CreatureEatBehavior can be loaded at a time.

Only one implementation of Brain can be loaded at a time.

Only one implementation of TileDrawer can be loaded at a time.

There can only be one implementation of TileAttribute with a given return value of "getName()" loaded at a time.

There can only be one implementation of CreatureAttribute with a given return value of "getName()" loaded at a time.

