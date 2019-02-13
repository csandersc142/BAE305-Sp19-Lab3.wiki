# Lab 3 - Circuit Analysis

# By: Brad Ballard & Christopher Sanders

# Summary
The basis of this lab was to use circuit simulators to model a circuit before we build it in real life. We also learned how to calculate voltages and currents through a resistor in a circuit when the resistors are in series and in parallel by applying KVL and KCL.  We also learned how to better understand a voltage divider circuit.

# Materials

For part 1, the Partsim circuit simulator was used.

For part 2 we used a breadboard, 8 resistors of various resistances, a DC power supply, and several strips of wire.

Part 3 was all based on calculations

For part 4 we used the TinkerCAD simulator

# Assembly Procedures

Assembly of part one was first done in the Partsim Program. 

![](https://github.com/csandersc142/BAE305-Sp19-Lab3/blob/master/Circuit%201%20Simulator.png)

A voltage source was connected to 3 resistors in series and then grounded. The value for voltage was 10 volts and the three resistors were: 1,000 ohms, 2,200 ohms, 5100 ohms respectfully. The circuit was then run on the simulation and the values for the voltages and current through each resistor were recorded. Once the simulation was run, The actual circuit was built. The voltages through each resistor was then measured and recorded.

Assembly for part 2 was done on a breadboard that was connected to a DC power supply. 

![](https://github.com/csandersc142/BAE305-Sp19-Lab3/blob/master/Circuit%202%20Build%20Breadboard%20Close-up.jpg)

Then 8 resistors of various resistances were connected together in the provided circuit. The voltage was set and the value for each voltage was then measured using the multimeter.  

![](https://github.com/csandersc142/BAE305-Sp19-Lab3/blob/master/Circuit%202%20Simulator.png)

The circuit was then built on the simulator and the appropriate measuring tools were used to obtain the current and voltage measurements at the appropriate locations.

Part 3 was all calculated based on the values given by the instructor. The scenario was provided and we had to calculate resistor values using the equation: Vout = (R2 / (R1 + R2)) * Vin.

The only component used in part 4 was the program TinkerCad. The simulation run was using a simulated Arduino board that was programed to have a light blink when connected to power.

# Test Equipment

Fluke 87 True RMS Multimeter
Partsim Program
TinkerCAD Program

# Test Procedures

See Assembly Procedures

# Test Results

Part 1

![](https://github.com/csandersc142/BAE305-Sp19-Lab3/blob/master/Part%201%20Table.png)

Part 2

![](https://github.com/csandersc142/BAE305-Sp19-Lab3/blob/master/Part%202%20Current%20Table.png)

Question 1:

We will now show that the currents entering and leaving the nodes add up:

1.	I1=I1			2.8mA=2.8mA

2.	I1=I2+I4+I5		2.8mA=993.7μA+697.6μA+1.08mA

3.	I5=I6+I7		1.08mA=9.79μA+1.07mA

![](https://github.com/csandersc142/BAE305-Sp19-Lab3/blob/master/Part%202%20Voltage%20Table.png)

Question 2:

Branch R2R3 and branch R4 have the same voltage drop because they start and end with the same node.  The same goes for branch R6 and R7R8.  These pairs do not have the same voltages when comparing one pair to the other.

Question 3:

There is a difference between these two pairs of branches because R5 makes a new “larger” branch.  In effect, this really creates another larger branch that has the same voltage as R2R3 and R4.

Part 3

Given a sensor (potentiometer) that ranges from 0 to 19.650kOhms and a 14.1V input, the correct resistance R? to be placed in series with the potentiometer so that the circuit will yield an output of 0-5V across the potentiometer is listed in the table below.  When set up as a standard voltage divider circuit, we see that if R2 is not the potentiometer, then Vout can never be 0V according to the voltage divider circuit equation.  We plugged in an output of 5V for the Vout of the equation, and a max resistance of 19.650kOhms for the potentiometer and arrived at the R? resistance shown below.

![](https://github.com/csandersc142/BAE305-Sp19-Lab3/blob/master/Part%203%20Table.png)

Q4:  Above, R1 is the potentiometer resistance when Vout=3.63V.

Q5:  Above, R2 is the potentiometer resistance when Vout=.354V.

Q6:  Above, R3 is the potentiometer resistance when Vout=1.09V.

Q7:  Using the voltage of 14.1V and the minimum resistance condition of the circuit where R2=0 and R1=35,764 Ohms, the max current for the circuit can be calculated using V=IR.  The result is shown above.

Part 4

The TA checked that we made the light blink on the simulated arduino.

# Discussion

The first attempt at measuring values on the second circuit did not go so well.  Unfortunately, there was an error in the lab description, which led us to use a 470 Ohm instead of 470,000 Ohm resistor in our first simulator build of this circuit.  We corrected the error later, once we caught the error after finding very different values on the simulator vs on the multimeter.

Another issue that we ran into early on in the lab (which we realized by subtle difference in voltage readings) was that our power supply did not correctly indicate the voltage output.  We corrected the issue promptly, as shown below.

![](https://github.com/csandersc142/BAE305-Sp19-Lab3/blob/master/Power%20Supply%20Reading%20on%20screen%20(not%20actual%20voltage).jpg)

![](https://github.com/csandersc142/BAE305-Sp19-Lab3/blob/master/Power%20Supply%20Voltage%20verification.jpg)

The corrected voltage is shown on the multimeter above.
