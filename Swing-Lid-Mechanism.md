## Overview

Sparcfire uses a swing lid design to sort recyclable and waste items.

When Sparcfire is waiting for an item to be placed inside, each flap is in locked position. Two solenoids hold each lid in place in their unpowered state. The solenoids 

I used a solenoid to provide the locking mechanism for each swing lid. When the solenoid is off, it blocks the lid from swinging, keeping it locked in place. When the solenoid is powered, the core retracts and allows its corresponding lid to swing freely. Heavy items will fall through the unlocked lid by gravity alone. Lighter items such as paper may need assistance from a servo motor which pulls the lid down. Counterweights on each lid help it return to its upright position and re-lock with the solenoids. An overhead camera monitors the process and detects if the item has fallen through the lid.

## The solenoid lock

<img src="https://github.com/gwsystems/sparcfire/blob/master/docs/solenoid.jpg" alt="solenoid" width="200" style="inline"/>  

Solenoids are linear actuators. They are often used in door latches and other "push-pull" applications. When power is applied to the coil, the core retracts. When power is removed, the core to its extended state.

<img src="https://github.com/gwsystems/sparcfire/blob/master/docs/solenoid_schematic.png" alt="schematic" width="500"/>


Two solenoids are used to lock each flap, one on each side. The solenoids are wired in parallel and therefore can be powered by a 12V DC source. A GPIO pin on the raspberry pi is used to drive a mosfet and actuate the solenoid. While the IRFZ44N mosfet can be controlled by the Pi's 3.3V output directly, it won't completely open the mosfet and allow the maximum drain current to flow through. An "octocoupler" is needed as an intermediate between the GPIO pin and mosfet to step up the voltage and completely open the mosfet.

A diode is placed in parallel with the solenoids to prevent "[flyback voltage](https://www.electronicshub.org/flyback-diode-or-freewheeling-diode/)" from damaging the circuit. Flyback voltage occurs when there is a sudden change in current through an inductive component (ie. when the solenoid turns on/off) and the solenoid creates a high voltage spike. This is avoided by adding a diode in parallel to the solenoid, which gives the voltage potential a path to dissipate. This schematic uses 2 1N4007 diodes to handle the current from both solenoids.