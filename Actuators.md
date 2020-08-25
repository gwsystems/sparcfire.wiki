# The swing lid mechanism

I used a solenoid to provide the locking mechanism for each swing lid. When the solenoid is off, it blocks the lid from swinging, keeping it locked in place. When the solenoid is powered, the core retracts and allows its corresponding lid to swing freely. Heavy items will fall through the unlocked lid by gravity alone. Lighter items such as paper may need assistance from a servo motor which pulls the lid down. Counterweights on each lid help it return to its upright position and re-lock with the solenoids. An overhead camera monitors the process and detects if the item has fallen through the lid.

## The solenoid lock

<img src="https://github.com/gwsystems/sparcfire/blob/master/docs/solenoid.jpg" alt="solenoid" width="200" style="block"/>  

<img src="https://github.com/gwsystems/sparcfire/blob/master/docs/solenoid_schematic.png" alt="schematic" width="500"/>


The solenoid is powered by a 12V source, and a IRFZ44N mosfet. The IRFZ44N mosfet has a Vgs threshold voltage of 2.1V, which enables it to be controlled by a GPIO pin. 

A diode is needed in parallel with the solenoids to prevent flyback voltage from damaging the circuit. "Flyback voltage" occurs when there is a sudden change in current through an inductive component (ie. when the solenoid turns on/off) and the solenoid creates a high voltage spike. This can be avoided by adding a diode in parallel to the solenoid, which will give the potential a path to dissipate. This schematic uses 2 1N007 diodes to handle the current flow from both solenoids.