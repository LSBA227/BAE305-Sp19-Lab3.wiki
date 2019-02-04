# Lab 3 - Circuit Simulation
# By: Lukas Banhidy and Stephen Woolums
# Summary
The goal of this lab was to use simulation software in order to do an analysis of a series and parallel circuit and compare these findings to actual values found on real circuits. A second goal of the lab was to understand how to find required sensor resistances for a potentiometer to make it output a specific voltage. The final goal was understand how to use TinkerCAD to make a simulation Arduino.
# Materials
Materials used were a bread board, resistors and wires, and a DMM.
# Assembly Procedures
# Step 1
The first step to the lab was building the series circuit pictured below.
![](https://github.com/LSBA227/BAE305-Sp19-Lab3/blob/master/Series_circuit.jpeg.jpg)
![](https://github.com/LSBA227/BAE305-Sp19-Lab3/blob/master/Series.jpeg)
# Step 2
 Next came building the parallel circuit.
![](https://github.com/LSBA227/BAE305-Sp19-Lab3/blob/master/Parallel_circuit.jpeg.jpg)
![](https://github.com/LSBA227/BAE305-Sp19-Lab3/blob/master/Parallel.jpeg)
# Test Procedure
For the first part of the lab with the series and parallel circuits, voltage drops were found on the physical circuit by applying the DMM across each leg of the resistor and the current was found by connecting the DMM in series with a resistor after removing one leg for the bread board. Current was only found on the series circuit due to the DMMs failing before being able to measure the resistance across the parallel circuit. To find the voltage and current on the simulation, each circuit was built in the program and a probe was applied at the resistors. Once this was done, a test could be run, providing the results of a perfect circuit that could be compared the actual circuit.
# Test Results
The following information was found from the series circuit:
![](https://github.com/LSBA227/BAE305-Sp19-Lab3/blob/master/table%201.jpg)

Branch currents were then found for the parallel circuit:

![](https://github.com/LSBA227/BAE305-Sp19-Lab3/blob/master/table2.jpg)

Next is the voltage drops found from the probes on the parallel circuit:

![](https://github.com/LSBA227/BAE305-Sp19-Lab3/blob/master/table3.jpg)

After that, resistances and the max current through the Potentiometer were found, providing the answers to Questions 3-6 (4-7 on the lab paper).

![](https://github.com/LSBA227/BAE305-Sp19-Lab3/blob/master/table4.jpg)

# Discussion

The final step with the TinkerCAD was straightforward after getting used to the program and where its controls were at. An Arduino was easily brought out and the LED on the board and the LED connected to the circuit blinked at different rates depending on the resistance being applied to the circuit after the dial was turned.
![](https://github.com/LSBA227/BAE305-Sp19-Lab3/blob/master/arduino.jpg)