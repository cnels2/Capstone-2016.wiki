### Sponsor Proposal
The company has tested, with limited success, a 3D metal printing machine. This machine joins a 3-axis computer controlled motion controller (CNC) designated to control the motion of the metal deposition process with a MIG welder to deposit the liquid metal. The CNC and the MIG welder will be joined into one unit to obtain a low cost, and simultaneously, a highly useable 3D printing machine. The main objective of the project is to create the control to integrate the 3-axis CNC and the MIG welding machine. The welder has two adjustments: feed of wire and current. The CNC has an analog data input and controls the speed of motion. Two, separate stepper motors are used to control the analog data for the wire feed and current. The programmable logic controller (PLC) will join the CNC and the MIG welder to create a single unit, the 3D metal printer.

### Starting Point


The groundwork of this project has been completed by Aram Kasparov, the project sponsor, as well as the 2015 Capstone team. At its current state, the 3D printing machine consists of a PC controlled motion controller (CNC), a MIG welder, an infrared temperature sensor, and a current measuring sensor. The CNC machine is a 3-axis (X, Y, and Z directions) controller used to control the motion of the metal deposition process. Three, separate servo motors control the direction for each axes. Each of these servo motors are driven by a driver which obtains its control commands from the PC. The PC controlling the CNC machine is running a Linux operating system. LinuxCNC, an open-source software, is used for programming and interfacing with the physical machine. The MIG/Flux cored welder is used to deposit the liquid metal. The welder has current and wire feed adjustment capabilities for controlling the weld. Two, separate stepper motors have been installed onto the welder in order to control these adjustments. The current sensor has the ability to measure up to 225A. It has been demonstrated to be fully functional and will be used to monitor the current of the weld. The current sensor will measure the level of current and as well the time between the current spikes. The infrared, non-contact temperature sensor is rated to measure temperatures up to 1800 degrees Celsius, however no tests have been performed using the temperature sensor yet.


At its current state, the machine is only able to successfully produce a single metal layer without issue. A successful feedback mechanism has not been incorporated to control the speed of the wire feed and the current level in order to insure that the next layers are smooth and not “blobby.” If the current is not high enough then the weld will not stick, and if the current is too high then it will damage the previous layer and compromise the precision of the object being printed. If the welder is not providing enough wire then the welds could be too far apart or too close together creating large blobs.


As of now, the adjustments of the current rating are performed manually. Thus, the initial deposition on the baseplate is set at a higher current rating so that it can “stick” whereas subsequent layers need to be set to a lower current ratings so it does not damage the previous layers. The feedback mechanism for wire feed is set to compensate the wire is being fed to slow but not if the wire feed is being fed to fast. A temperature sensor was implemented, but not thoroughly tested, by the former group. The temperature sensor will be used to measure the external area around the weld and should communicate to the controller the appropriate range the current should be set to. The data obtained from the temperature sensor will also be used to initialize the torch routine. During the initial deposition, the baseplate must be properly warmed up to an appropriate temperature. If the temperature of the baseplate is too low, the machine will produce a “cold weld.” If the following layers of metal are deposited on a surface that is too hot, the deposition will re-melt the previous layer and any manner of precision will be lost.


There is also no single unit graphical user interface. Multiple windows need to be operated on to perform the current tasks. Which is not practical since a minimum group of three is needed to operate the machine. One group member must supervise the CNC GUI in order to verify that it functioning correctly and stop the machine if an unforeseen error occurs. Another group member must execute and control the PLC software so that the welder and CNC machine are communicating properly and that it is depositing metal as intended. Lastly, another group member must be looking at the actual metal deposition and verify that it is function correctly and that the machine is damaging itself in an unforeseen way.


### Goals

Several ideas were generated to optimize the 3D machine however these were not completed in the allotted time by the former team. One of the primary modifications that will be incorporated into the design will be the wire feed speed based on the spacing of the current spikes. The optimal spacing of time between two current peaks is roughly 25 milliseconds. If the spacing falls below this reference value, the speed of the wire feed will need to increase. Conversely, if the spacing exceeds this reference value, the speed of the wire feed will need to decrease back down to the optimal spacing range. A second modification will be to measure the height of the current spikes as well as the temperature of the external area of the metal being deposited. Based on the temperature of the surrounding area, the current should adjust into an appropriate range. Finally, a graphical user interface (GUI) will be implemented in order to reduce and simplify the number of controls the user must perform and to decrease the amount of users in order to operate the machine. A real time depiction of the data from the current and temperature sensors as well as the current wire speed will be integrated into the design. If time permits, the team would like to automate the torch routine to heat the base plate. Currently, if the baseplate is too cool the metal deposited will not “stick” properly, thus, the base plate is heated up manually by a torch. With the addition of these modifications, the team plans to develop a successful 3D metal print based on a simple CAD drawing.

### Requirement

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

