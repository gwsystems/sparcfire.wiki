# The swing lid mechanism

I used a solenoid to provide the locking mechanism for each swing lid. When the solenoid is off, it blocks the lid from swinging, keeping it locked in place. When the solenoid is powered, the core retracts and allows its corresponding lid to swing freely. Heavy items will fall through the unlocked lid by gravity alone. Lighter items such as paper may need assistance from a servo motor which pulls the lid down. Counterweights on each lid help it return to its upright position and re-lock with the solenoids. An overhead camera monitors the process and detects if the item has fallen through the lid.

## The solenoid lock

<img src="https://github.com/gwsystems/sparcfire/blob/master/docs/solenoid.jpg" alt="solenoid" width="200" style="block"/>  

<img src="https://github.com/gwsystems/sparcfire/blob/master/docs/solenoid_schematic.png" alt="schematic" width="500"/>

Schematic. Where the motor is a solenoid and the Arduino is a pi.

The solenoid is powered by a 12V source, and a IRFZ44N mosfet. The IRFZ44N mosfet has a Vgs threshold voltage of 2.1V, which enables it to be controlled by a GPIO pin. A diode prevents current stored in the solenoid from flowing the wrong way and damaging circuit components.