## Energy System
Energy is stored as units referred to as kJ (kilo-Joules). However, the energy unit is arbitrarily designed, and not consistent with real world Joules of energy.\
Machine blocks have sides that function as either energy outputs, inputs, or pass throughs. They can produce, consume, or store energy in an internal buffer. Energy cables look and function very similar to those from classic tech mods, except they are not active block entities. When a machine block is placed, it will run a flood fill search of connected energy cables and pass through blocks to find other machine's energy ports.

## Fluid Resources
Currently, there are three fluid resources relating to the machines. They are water, oxygen, and hydrogen. Each fluid resource has a unique pipe block that uses a block entity to transfer mass units of fluid.\
Water is collected by submerging and powering a pump block in a sufficiently large body of water (usually the ocean) or by putting ice into an extractor connected to water pipes. Water is stored in simple tanks that look like a glass column that will transfer water down to connected tanks and pipes.\
Oxygen and hydrogen can both be produced by connecting an electrolyzer to a supply of water and oxygen and hydrogen tanks. These tanks are multiblock structures consisting of a closed space with metal block walls, a fluid tank controller block, and at least one fluid valve. The controller block will need to be right clicked after construction to initialize the fluid tank. Valves can cycle mode between input, output, and closed by right clicking them with a wrench.

## Stirling Engine
Produces energy from regular furnace fuels.

## Electric Furnace
