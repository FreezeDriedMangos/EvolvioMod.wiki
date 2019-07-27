Welcome to the EvolvioMod wiki!

# Introduction

### Background

Hello and welcome to the newest version of Evolv.io, Evolv.io Mod! Evolv.io is a program that was originally developed by [carykh](https://www.youtube.com/channel/UC9z7EZAbkphEMg0SP7rw44A). He stopped developing it around October 2016 and released the code as open source. About two years later, I picked up the open source code. Since then, I've developed a modding API and gutted as much as I could, putting the code I removed into the mods "Evolvio Original" and "Evolvio Color".

### What is Evolv.io?

Evolv.io is a simulation program attempting to create creatures that interact with their environment in interesting ways, evolving over time to exhibit behavior that better suits thier environment. Creatures that are able to survive and reproduce can further the continuation of their genes. The most ambitious goal of this project is to create some small form of artificial life.

## Simulation Overview

The world of Evolvio consists of two parts: the world "board" and the circular creatures.

### World Board

The world is made up of a grid of tiles. Every tile has the same set of attributes, though each tile may have different values for each attribute. For example, if I load the Fertility file from the Evolvio Original mod, every tile will have the "Fertility" attribute. However, every tile will have a different level of fertility.

### Creatures

Creatures have attributes as well, and they work the same way as tile attributes. Creatures also each have their own brain. The brain's inputs are determined by the CreaturePeripheral files you have loaded. The CreaturePeripheral interface serves to allow users to create new sensory organs for the creatures. The brain's required outputs are determined by the CreatureAction files you have loaded.

Every game tic, the creatures' brains are updated, allowing them to set new values for their required outputs and account for the new values of their inputs.

## UI

There are two main UI views: the main view and the creature view. In both views, the left half of the screen is always occupied by a view of the world board. 

### Main View

In the main view, there are three unique features: the creature ranking, the button pad, and the population graph. 

Common to both views are the calendar, population counter, and temperature bar. The calendar displays the year and season. The min and max temperature can be changed by clicking and dragging on the white bar on the temperature bar.

### Creature View

The creature view is accessed by clicking on a creature in the ranking list or by clicking on a creature in the world board view. In this view, the left hand of the UI shows a list of the creature's attributes, including core details like name and energy, along with the names and values of any `CreatureAttribute`s added via mods.

In between this list and the temperature bar is a visual representation of the creature's brain.  

## [Show me how to use the program!](https://github.com/ClayDiGiorgio/EvolvioMod/wiki/User's-Guide) 

## [I want to develop a mod for the program!](https://github.com/ClayDiGiorgio/EvolvioMod/wiki/Developer's-Guide)

### [Show me the javadoc!](https://claydigiorgio.github.io/EvolvioMod/)