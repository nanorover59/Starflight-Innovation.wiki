# Energy System
Energy is stored as units referred to as kJ (kilo-Joules). However, the energy unit is arbitrarily designed, and not consistent with real world Joules of energy.\
Machine blocks have sides that function as either energy outputs, inputs, or pass throughs. They can produce, consume, or store energy in an internal buffer. Energy cables look and function very similar to those from classic tech mods, except they are not active block entities. When a machine block is placed, it will run a flood fill search of connected energy cables and pass through blocks to find other machine's energy ports.
***

# Fluid Resources
Currently, there are three fluid resources relating to the machines. They are water, oxygen, and hydrogen. Each fluid resource has a unique pipe block that uses a block entity to transfer mass units of fluid.\
Water is collected by submerging and powering a pump block in a sufficiently large body of water (usually the ocean) or by putting ice into an extractor connected to water pipes. Water is stored in simple tanks that look like a glass column and transfers down to connected tanks and pipes.\
Oxygen and hydrogen can both be produced by connecting an electrolyzer to a supply of water and oxygen and hydrogen tanks. These tanks are multiblock structures consisting of a closed space with metal block walls, a fluid tank controller block, and at least one fluid valve. The controller will need to be right clicked after construction to initialize the fluid tank. Valves can cycle mode between input, output, and closed by right clicking them with a wrench. Note that valves are not dependent on a type of fluid until they are part of an active tank.\
Balloons for airships are similar to regular fluid tanks, except they are made of reinforced fabric and have one balloon controller that functions as a single valve.\
**WARNING: A loaded oxygen or hydrogen tank that is punctured will explode!**
***

# Electric Machines

## Stirling Engine
Produces energy from regular furnace fuels. Intended to be the starting energy source in survival mode.

## Electric Furnace
A furnace powered by external energy that can take any vanilla furnace, blast furnace, or smoker recipe. It is also required to smelt bauxite into aluminum and ilmenite into titanium.

## Fluid Pump
Actively pumps mass units of fluid from the input side and pushes them to any available space on the output side. Useful for moving fluid between tanks quickly. Also functions as an unlimited water source when submerged in a large body of water like the ocean.

## Electrolyzer
Takes water and produces oxygen and hydrogen. Note that any type of pipe can connect to any side and there is no GUI.

## Vacuum Furnace
A faster electric furnace that is significantly more energy efficient in a vacuum than at sea level air pressure. It is required to smelt substrate from quartz.

## Metal Fabricator
A more advanced CNC mill type of machine for crafting certain metal parts. Part drawings found as loot from structures will unlock more recipes when placed in the top left slot. In order to work, an end mill needs to be placed in the top right slot and will have a limited durability.

## Extractor
A furnace-like machine for extracting fluids or the processing of resources that benefits from this process. Primarily used to extract water from ice and send it to connected pipes and tanks. Other recipes include...
* A more efficient rubber recipe.
* Aerogel from aeroplankton.
* Mineral resources and a small amount of oxygen from regolith.

## Atmosphere Generator
Used to fill sealed bases with breathable air. Requires an oxygen supply to flood fill the closed space when activated with redstone, and a small amount of electric power to maintain the atmosphere.

## Solar Panel
Produces energy when directly exposed to sunlight. Power output varies depending on the position of the sun in the sky and also the distance from the sun. The solar distance multiplier follows the inverse square law.

## Battery Bank
Stores energy inside battery cell items in its inventory. Goes well with solar power for machines.

## Light Column
Just a light source that uses a small amount of power. Acts as an axial pass through to supply a connected line of light columns.

## Lunar Lamp
Another light source. Acts as a pass through in any direction.

## Breaker Switch
Not really a machine that produces or consumes power. It is an axial pass through that can be turned on and off with redstone.