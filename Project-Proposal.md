### Sponsor Proposal

The company has tested, with limited success, a 3D metal printing machine. This machine joins a 3-axis computer controlled motion controller (CNC) designated to control the motion of the metal deposition process and a MIG welder to deposit the liquid metal. The CNC and the MIG welder will be joined into one unit to obtain a low cost, and simultaneously, a highly useable 3D printing machine. The main objective of the project is to create the control to integrate the 3-axis CNC and the MIG welding machine. The welder has two adjustments: feed of wire and current. The CNC has an analog data input and controls the speed of motion. Two, separate stepper motors are used to control the analog data for the wire feed and current. The programmable logic controller (PLC) will join the CNC and the MIG welder to create a single unit, the 3D metal printer.

### Starting Point

### Goals

Many ideas were generated in order to optimize the 3D machine however these were not completed in the allotted time by the former group. One of the primary modifications that will be incorporated in to the design will be the wire feed speed based on the spacing of the current spikes. The optimal spacing of time between two current peaks is roughly 25 milliseconds. If the spacing falls below this reference value, the speed of the wire feed will need to increase. Conversely, if the spacing exceeds this reference value, the speed of the wire feed will need to decrease back down to the optimal spacing range. A second modification will be to measure the height of the current spikes as well as the temperature of the external area of the metal being deposited. Based on the temperature of the surrounding area, the current should adjust into an appropriate range. Finally, a graphical user interface (GUI) will be implemented in order to reduce and simplify the number of controls the user must perform. If time permits, the group would like to automate the torch routine to light the baseplate. Currently, if the baseplate is too cool the metal deposited will not “stick” properly, thus, the baseplate is heated up manually by a torch. With the addition of these modifications, the group plans to develop a successful 3D metal print based on a simple CAD drawing.

### Requirements

* Must use a wire feed welder
* Welder must have a control system
* Must measure weld temperature
* Must measure weld current
* Must use both previous parameters to estimate current quality of weld
* Must use “G code” as inputs
* Must control when material is being deposited
* Must have user interface
* Should allow for welder thermal shutdown
* Should measure wire speed from welder
