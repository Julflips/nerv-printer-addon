# Nerv Suppression Printer

The suppression module uses color suppression with the 2-layer technique.
A staircased map is split into two separate 2-block-tall layers with a layer of glass in between.
The map loads the area with both layers placed, removes the top layer by mining, and loads the cleared area again with the suppression technique, resulting in every second block being updated.
This is repeated for all lines, and the lower layer is cleared.
We can parallelize this process by having multiple bots work on different lines simultaneously.
Bots are always assigned to a layer upon registration.
They cannot switch layers on their own and have to be moved to the correct one before starting the print.

[![Suppression Printer](https://img.youtube.com/vi/D55bpYUx67w/0.jpg)](https://youtu.be/D55bpYUx67w)

## NBT File Generation

When generating the NBT file, select any "standard" staircasing option, such as "valley" or "classic".
Nerv will generate its own suppressed version of the map internally.
Do **not** use any staircasing that already performs some form of suppression.
It will interfere with Nerv's understanding of the map.
Nerv needs 1x1 maps as an NBT file each, so always export large maps as a 1x1 split zip and extract them.
Put the NBT in the "nerv-printer" folder created with the instructions from the main page of this repository.

## Schematic Setup

Align the schematic by following the instructions on the signs in the schematic of the full version.
The minimal version has to be placed the same way.
I highly recommend placing the schematic on a mushroom island or the End, as those are the easiest places to spawn-proof.
Other locations might require placing a significant amount of light sources.
The dolphin can be replaced and is just there to refresh the items and keep them from despawning.
The glass floor is only needed for transparent maps.
The top glass layer is only needed for non-airplace environments and for protection against phantoms.
The fence gates at the south are an optional dump station that does not need to be registered and can be turned off in the settings.
However, it is faster for the bot to dump there instead of the north side.
Add Haste, Regeneration, and Speed beacons around (not on) the map area if you want to.

You can invent your own schematics and register them with Nerv, but it will assume all resources are placed on the north side.

## Registration

To register everything, follow the instructions the module gives you.
When you are done, save the registered components using the "save config" button in the settings before you start the print.
You can load setups with the corresponding button in the settings or set a config as default.

The first account enabling the module will become the "master" and create a TCP server all other accounts will connect to.
Other accounts will notice the TCP server and become a "slave".
Slave accounts will tell you on startup which layer they belong to.
The layer is determined by the order in which the bots are registered.
The selected layer alternates between up and down, starting with up.
The master bot is always on the lower layer and starts the print by pressing a button block.
Make sure all bots have the config loaded before starting.

## Tips & Tricks

### Doing a Reset
If things go wrong, you might want to do a reset of the current print.
First, the slave system needs to be reset.
You can either relaunch every bot instance or use the "Reset Slave System" button on the master account.
It will also trigger a reset on the slave accounts.
To continue printing, you might need to clear the map area if parts of it were already mined.
If that is the case, press the "Clear Map Area & Start" button.
It will mine everything that's left before starting the next map like normal.

### Choosing the Correct Materials
Picking the right materials can significantly improve print times, as it affects the most time-intensive process: mining.
I recommend checking the break time of material options for a color before committing to one.
A common improvement is to replace concrete blocks with glazed terracotta, as they share common colors and break faster.
Also, terracotta (not glazed) can be recolored, while concrete cannot.
Watch out for blocks that could change their state while being placed, like dirt placed next to grass.
