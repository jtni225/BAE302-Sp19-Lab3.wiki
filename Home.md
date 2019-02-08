# Lab 3 - Circuit Simulation

# By: Amelia Bolin, James Nichols, and Thomas Ruggles
# Summary
Lab goal; summary of work performed; summary of outcome
Lab 1 will be somewhat different since this is an introduction to the equipment.
# Materials
-The following resistors:  
-Breadboard  
-Computer with internet access  
# Assembly Procedures
Provide basic summary of steps performed in lab (Do not copy and paste from lab assignment.) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.
1. The following circuit was built on the breadboard and in partsim online circuit simulator.
![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/BAE%20305%20Lab%203%20Circuit%201.JPEG
2. Current and voltage across each resistor were measured on both the breadboard and the simulated circuit
3. The next circuit was built on the breadboard and the simulator
![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/BAE%20305%20Lab%203%20Circuit%202.JPEG)
4. Current through each branch was measured on the breadboard and simulated circuit
5. The voltage drop across each resistor was measured for both circuits
I am now including an image as an example: 
![](https://github.com/joedvorak/BAE305-Sp19-Lab1/blob/master/Repository%20Creation.png)
# Test Equipment
List multimeters and other equipment used for testing and creating results.
# Test Procedures
How did you test the system to get your results
# Test Results
The first table, Part 1.1, displays both the PartSim simulated voltages as well as measured voltages across each resistor in the first circuit

![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/Screen%20Shot%202019-01-31%20at%209.03.51%20PM.png)

The second table, Part 1.2, displays both the PartSim simulated current as well as measured current through the first circuit

![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/Screen%20Shot%202019-01-31%20at%209.04.57%20PM.png)

The third table, Part 2.1, displays both the PartSim simulated current as well as measured current through each branch in the second circuit

![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/Screen%20Shot%202019-01-31%20at%209.46.13%20PM.png)

The fourth table, Part 2.2, displays both the PartSim simulated voltage as well as measured voltage across each resistor in the second circuit

![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/Screen%20Shot%202019-01-31%20at%209.05.21%20PM.png)

The final table, Part 3, displays:
1. the resistance (R?) needed to be placed in series with the sensor to yield a maximum voltage output of 5V across the sensor
2. the sensor resistance (R1) when the sensor reads 3.63V across the sensor
3. the sensor resistance (R2) when the sensor reads 0.354V across the nsor
4. the sensor resistance (R3) when the sensor reads 1.09V across the sensor
5. The maximum current (Imax) for the third circuit

![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/Screen%20Shot%202019-01-31%20at%209.05.31%20PM.png)
# Discussion

The measured values obtained for the actual circuits were very close to those obtained through simulation in PartSim. Therefore, verifying the circuits were constructed correctly and proper measurements were obtained. The slight differences are possibly from human error or resistance values being slightly different due to the tolerance range.

The voltage across the branch containing R2 and R3 is the same as the voltage across R4. In addition the voltage across R6 is the same as the voltage across the branch containing R7 and R8. This is due to the fact that these sets of branches are in parallel with one another. This means they share the same nodes and therefore have the same differences in voltage. The differences in voltage across different branches come from a resistor being placed in series with those branches. This resistor being placed in series creates a voltage difference across the resistor. This is why the two sets of branches in parallel have different voltages, because R5 is in series with them. This is also causing a difference of voltage from the power supply as R1 is placed in series with the voltage supply, before the other components.