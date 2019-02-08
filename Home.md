# Lab 3 - Circuit Simulation

# By: Amelia Bolin, James Nichols, and Thomas Ruggles
# Summary
In this lab, different circuits were simulated using a software called PartSim in order to validate key circuit laws (KVL, KCL, Thevenin). This was done by constructing a circuit on a breadboard and then creating the same circuit within PartSim. Different voltages across different parts of the circuit were measured using multimeters on the physical circuit and using PartSim. These values were then compared to validate the various circuit laws.  
# Materials
-The following resistors (Ohms): 220, 1K, 2.2K, 3.3K, 4.7K, 5.1K, 6.8K, 10K, 470K   
-Breadboard  
-Computer with internet access  
# Assembly Procedures
1. The following circuit was built on the breadboard and in partsim online circuit simulator.
![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/lab%203%20schem%201.png)  
![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/BAE%20305%20Lab%203%20Circuit%201.JPEG)
2. Current was measured on both the breadboard and the simulated circuit  
3. Voltage across each resistor were measured on both the breadboard and the simulated circuit  
4. The next circuit was built on the breadboard and the simulator  
![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/%3Bab%203%20schem%202%20final.png) 
![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/BAE%20305%20Lab%203%20Circuit%202.JPEG)
5. Current through each branch was measured on the breadboard and simulated circuit
6. The voltage drop across each resistor was measured for both circuits
# Test Equipment
* DMM Multimeter
* PartSim
# Test Procedures
On the circuit, we used the multimeter for all measurements. Voltage drops were measured by placing the multimeter in parallel with the component in question. Current was measured by placing the multimeter in series in the loop in question. On the partsim simulator, measurements were taken using the probe tab. Probes were created to measure current or voltage at various places in the circuit. When the simulation was run, we obtained the expected values from the output report. 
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
3. the sensor resistance (R2) when the sensor reads 0.354V across the sensor
4. the sensor resistance (R3) when the sensor reads 1.09V across the sensor
5. The maximum current (Imax) for the third circuit

![](https://github.com/jtni225/BAE302-Sp19-Lab3/blob/master/Screen%20Shot%202019-01-31%20at%209.05.31%20PM.png)
# Discussion

The measured values obtained for the actual circuits were very close to those obtained through simulation in PartSim. Therefore, verifying the circuits were constructed correctly and proper measurements were obtained. The slight differences are possibly from human error or resistance values being slightly different due to the tolerance range.

It was also verified that the voltage entering each node was equal to the current exiting each node for both the simulated and measured values of the second circuit.
* Node 1:

I1 = I2 + I4 + I5

Simulated: 2.633mA = 0.944mA + 0.662mA + 1.026mA

Measured: 2.58mA = 0.84mA + 0.606mA + 1mA
* Node 2:

I5 = I6 + I7

Simulated: 1.026mA = 1.015mA + 0.009299mA

Measured: 1ma = .0091mA + 1mA

The voltage across the branch containing R2 and R3 is the same as the voltage across R4. In addition the voltage across R6 is the same as the voltage across the branch containing R7 and R8. This is due to the fact that these sets of branches are in parallel with one another. This means they share the same nodes and therefore have the same differences in voltage. The differences in voltage across different branches come from a resistor being placed in series with those branches. This resistor being placed in series creates a voltage difference across the resistor. This is why the two sets of branches in parallel have different voltages, because R5 is in series with them. This is also causing a difference of voltage from the power supply as R1 is placed in series with the voltage supply, before the other components.