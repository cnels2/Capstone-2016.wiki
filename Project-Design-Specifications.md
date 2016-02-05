###PDS

**Introduction**  
AK Technology, a Portland based company, is working with a team to design a fully functional 3D metal printer. The intent of the 3D metal printer is to replicate a CAD design, to produce a simple model, out of a highly durable metal. AK Technology’s plan is to research and develop parts for all sorts of use particularly focusing on manufacturing pumps and compressors. High precision is not highly regarded in the initial development of the printer, however future advancements may allow for greater detail in the manufacturing process.



**Constraints**  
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


**Function**  
The 3D metal printer incorporates the use of a computer numerical control (CNC) machine to determine the precise locations of the metal deposition process. A MIG welder is implemented to distribute the liquid metal. The welder has two capabilities, wire feed speed and level of current, which are both controlled by stepper motors. Two sensors, one for measuring current level and the other for measuring temperature have been implemented into the design. The current sensor measures the level of current from the welder and will aid in determining the time between each droplet of metal, shown as current spikes. The temperature sensor measures the external area of the weld. Finally, the incremental encoder is used to measure the actual speed of the wire emitted from the welder. Each of these major components are connected a programmable logic device that sends and receives data programmed by the user. Based on the data obtained, the machine adjusts its wire feed speed and current level to produce a smooth and evenly spaced weld. 

**Components**   
The 3D metal printer is composed of five major components: CNC machine, welder, current sensor, temperature sensor and the incremental encoder.

* The CNC machine is a 3-axis (X, Y, and Z directions) controller used to control the motion of the metal deposition process. Three, separate servo motors control the direction for each axes. Each of these servo motors are driven by a driver which obtains its control commands from a PC.

* The MIG/Flux cored welder is used to deposit the liquid metal. The welder has current and wire feed adjustment capabilities for controlling the weld. Two, separate stepper motors have been installed onto the welder in order to control these adjustments. 

* The current sensor has the ability to measure up to 225A. The current sensor will measure the level of current and as well aid in determining the distance between current spikes. 

* The infrared, non-contact temperature sensor is rated to measure temperatures up to 1800 degrees Celsius. The temperature sensor has a focus point at 450 mm (18 in). It will be used to measure the temperature of the area around the weld. 

* The incremental encoder is used to measure the actual wire speed of the welder wire. 

**Materials**  
The 3D metal printer will print models using steel. Further advancements to the machine will incorporate various other types of metals such as carbon steel, titanium, stainless steel and aluminum. Any materials used should be highly durable and should be strong enough to withstand high temperatures.

**Ergonomics**  
The components of the design should be laid out in a manner such that they are easily visible to the user. Implementation of the GUI will alleviate the user from having to move from one monitor to the next. The single monitor design should be adjusted to proper eye level of the user. 

**Safety**  
The 3D metal printer should meet all safety standards. Any mechanisms used must not allow fingers or part of the human body to be trapped. All wires and components should be properly secured to a board. They should not obstruct the user from reaching any part of the machine or allow potential for injury. While observing the internal components of the machine, the user should be equipped with safety glasses to protect against sparks that are emitted during the printing process.
