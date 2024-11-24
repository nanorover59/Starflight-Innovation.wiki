# Construction
The basic parts of a rocket are a single rocket controller, oxygen and hydrogen tanks for propellant, and rocket engines for propulsion.\
The storage densities of oxygen and hydrogen tanks were chosen so that equal volumes are needed for complete combustion of both. Build the propellant tanks as hollow structures of metal blocks like structural aluminum, with a single fluid tank controller and at least one valve each. Right click the fluid tank controllers to initialize them, and connect the valves to an electrolyzer with pipes to start loading oxygen and hydrogen.\
In order to leave the ground, the rocket will need more force in thrust from its engines than there is force from its weight. Weight depends on the total mass of the rocket including construction blocks and fuel, and also a planet's surface gravity. The lack of gravity in orbit means that any non-zero amount of thrust is valid, until you attempt to land.

<p align="center"><img src="https://github.com/user-attachments/assets/9f97f490-ed01-41a7-be8a-f278fa5db714" width="320"><img src="https://github.com/user-attachments/assets/72950e01-8ce9-49fc-b8b1-86fba64afa67" width="320">
<p align="center"><i>Cross section views of a basic rocket. Any connected pipes should be removed before launch.</i>

### Rocket Engines
Rocket engines are characterized by their thrust _and fuel efficiency_. Efficiency is measured as seconds of specific impulse (ISP). This is formally defined as the number of seconds a rocket engine can theoretically accelerate its own mass at one G (Earth's surface gravity). A rocket engine will always have a higher efficiency in a vacuum than at sea level pressure, with some being optimized for very high vacuum efficiency. For reasons of gameplay simplicity, all blocks are assumed to have a mass density of 50kg/m^3 and rocket engine efficiency is much higher than real world examples of hydrogen-oxygen rocket engines. There is no rocket staging unless you count leaving behind dry mass after reaching orbit or the surface of a planet.

### Delta-V
Delta-V is defined as the impulse per unit of mass a spacecraft needs to perform a maneuver. It is measured in units of speed (m/s).\
The total delta-V of a rocket is the theoretical final speed if it used all of its fuel to move in a straight line. Reaching orbit, transferring to another planet, and landing all require some amount of velocity change. This makes delta-V a more sensible measure of how "far away" a location in space is in terms of fuel use and engine efficiency.\
The deeper you descend into a gravity well and slow down, or the higher you climb out of a gravity well and speed up, the more delta-V is required. For example, this makes Mercury the most fuel costly planet to travel to, despite being the most frequent nearest planet to Earth.\
When building a rocket, make sure it has enough delta-V to perform all of the maneuvers you need plus a little bit extra for manual landing. Landing on a planet with an atmosphere requires very little delta-V for the maneuver because slowing down with air friction is assumed. Likewise, reaching orbit requires more delta-V with increasing atmospheric pressure. The planetarium GUI can be used to preview the amount of delta-V needed to reach orbit, land, and transfer between orbits of different planets. Any space navigation prompt will state the required delta-V.\
**If you run out of fuel while in orbit, an uncontrolled landing and rapid unscheduled disassembly will occur.**

### Attitude Control
If you are manually piloting a rocket and it is slow to respond, There are blocks you can add to increase the controllable torque...
* Reaction wheels are cylindrical weights spun at high speeds to change the angular momentum of a larger structure. The reaction wheel blocks in this mod will simply apply a torque about their central axis. Adding more to a rocket will produce more torque.
* RCS thrusters are very small rocket engines fired at some distance and angle from the rocket's center of mass to apply a force and resulting torque. Note that they will use fuel and can affect linear velocity.
* Gimbal rocket engines are mounted on a base that can rotate side-to-side, vectoring the thrust for a controllable torque on the rest of the structure.

# Build and Launch
Once a rocket is constructed and fueled, you can right click the rocket controller to open its GUI. Press "Build" in the upper left corner to perform a flood-fill scan that will detect all blocks that are part of the structure. It needs to be separated from any adjacent terrain by landing legs or another block the flood-fill is not allowed to continue through. Once successfully built, you will see important technical readouts including the mass, propellant levels, thrust, and delta-V. If the delta-V to orbit is red, there is not enough fuel to reach orbit. If the delta-V to surface is red, there is not enough fuel to land safely. To take flight, press "Launch".

<p align="center"><img src="https://github.com/user-attachments/assets/0656310b-e1d9-463a-bda8-8a2160c50e1e" width="640">

# Flight Controls
The keyboard control scheme is mostly inspired by the game Kerbal Space Program.
<br />Note: Keyboard input is currently hard coded to avoid interference from vanilla key binds. Configuration is not yet implemented.
* Throttle Up: **L SHIFT**
* Throttle Down: **L CTRL**
* Max Throttle: **Z**
* Zero Throttle: **X**
* Pitch Forward: **W**
* Pitch Backward: **S**
* Yaw Left: **A**
* Yaw Right: **D**
* Roll Counter-Clockwise: **Q**
* Roll Clockwise: **E**
* RCS Translate Forward: **I**
* RCS Translate Backward: **K**
* RCS Translate Left: **J**
* RCS Translate Right: **L**
* RCS Translate Up: **U**
* RCS Translate Down: **O**
* Zero Gravity Stop: **HOLD SPACE BAR**