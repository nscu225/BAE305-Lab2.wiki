# Laboratory Report for Lab 2 of BAE305 Spring 2024
# Lab 2 – For Good Measure
By: Kynady Thomas and Natalie Cupples

February 10, 2025

# Summary DONE
The goal of this lab was to understand basic laws (Kirchhoff's Voltage Law (KVL), Kirchhoff's Current Law (KCL), and Ohm's Law) by building and analyzing electrical circuits. To do this, we copied a series circuit diagram and soldered the wires to a breadboard, taking measurements before and after. We also made a prototype parallel circuit to verify KVL and KCL, both which can be simplified using Thevenin's and superposition theorems. By the end of this lab, we successfully built and soldered an electrical circuit and calculated/recorded data for various components.

# Materials DONE
*  A Soldering Station
*  A Small Piece of Solder
*  A Breadboard
*  Resistors: 1 k&Omega;, 2 x 2.2 k&Omega;, 4.7 k&Omega;, 5.1 k&Omega;, 6.8 k&Omega;, 15 k&Omega;, 220 k&Omega;
*  Small wires for connecting components


# Assembly Procedures

Objective 1:
1.1. We verified the resistance of 1 k&Omega;, 2.2 k&Omega;, and 5.1 k&Omega; resistors
- Turn on the Fluke DMM
- Connect the positive and common leads to each side of the resistor
- Read and record the value displayed in Ohms

1.2. We built the given series circuit using the soldering kit
- Place the resistors in the breadboard to mimic the circuit below
![](https://media-hosting.imagekit.io//3f82b2ab67b442f7/Picture1.jpg?Expires=1833637590&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=iNv2zac4SSVxKydbygHBGx8SpQ0KB8PCK6HMOOXqp93Xzk7ig3PrAoxdPdXf1~nEzZrSNxnYvNVKWFky7lmipjrJOJgNUtnFG~HfB4OtYETitathcdYrq4U8g9terSim97I8xLY5WicsNNXsP1-y5v1RFxQVXS~3io4HoE6utfNF5ASYqTzflGOQGVHWJkmUtxPsx9NWhEdF8S63ZnfMcIAJoTeJb6Fyc33VE0oYxFILX9IetLVW-iscnXboz7ha8YNpRj7HCRD3yYlhEccJTsPXH9OmMsqEa4gAaaAwh3p4VoYakUEbfP04ObBYIRq~-G9id1Y-niXMgcvayqNmkA__)
- Turn on the Soldering Station and set the temperature to 700°F 
- Once heated, wipe the iron on a wet sponge to clean
- Flip the breadboard over so the resistor wires are exposed
- Take your soldering wire and touch to the iron until a small bead forms
- Repeat this over each wire until all components are soldered onto the board

Objective 2:
2.1. We measured the voltage drop across each resistor and the current in the series circuit
- Plug in and turn on the DC Power Supply and set at 10VDC
- Measure the voltage of each resistor using the DMM and record the drop value
- Switch the DMM to DC and to read mA
- Connect the DMM leads in series with the circuit and record the current value

2.2. We verified the resistance of the remaining resistors
- Turn on the Fluke DMM
- Connect the positive and common leads to each side of the resistor
- Read and record the value displayed in Ohms

2.3 We built a parallel circuit and took various measurements
- Using the diagram below, create a similar circuit using all of the given resistors
![](https://media-hosting.imagekit.io//480b29d80be84105/Picture1.jpg?Expires=1833637644&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=EB8MNl2dAFabA--zz2F0O2Gnbz~Z~aCXRcEGCYbEF3o4ev9~XsTN34eapfXTzcuW5GMlRP36VnsYi5mDD48fVpei84GZ51umj85~gvVxcEOiuRTc1P0OBZDUDkarHhZLcBtFq~TF496Ww~nGOeTj2byvUFrVzxMT09by7SwzeIG-6Sc8HxLE8dT7JspU1CTOV2xjKivgUitgZEh0PSyOPFvMmBytFbcigoYPzPGSpEej-FlqrItTZpOcbtzAA6w69EZPxF8RY2IeHZ~Vt4d5klg2NjcOfDNg8gSiVKZBwN3ThDyRxgfPepwpGHLQpwk1KcXsfdsjM6zJU97yt3zMNQ__)
- Repeat Step 2.1 and measure/record the voltage drop and current across R5 (2.2 k&Omega;)
- Remove R5 from the circuit
- Measure the currents through the circuits after R1 (4.7 k&Omega;), before R2 (6.8 k&Omega;), and before R4(220 k&Omega;)
- Repeat Step 2.1 and measure/record the voltage drop across all resistors


# Test Equipment DONE
1. Digital Multimeter
2. DC Power Supply

# Test Procedures DONE
Objective 1
Part 1- Series Circuit
1. Verify the resistor values using the DMM by placing the leads in parallel with the resistor being measured.
2. Build the circuit shown in Figure 1 by soldering the components to a solder breadboard. Set the Soldering iron to approximately 730 deg F.
Objective 2
Part 1- Series Circuit
1. Set the DC Power Supply to 10V and connect it to the circuit.
2. Using the DMM, measure the voltage drop across each resistor by placing the probes in parallel with the resistor. Make sure the DMM is set to measure DC voltage.
3.Measure the current in the circuit by placing the leads in series with the component being measured. 
4. Record each result in a table.
Part 2- Parallel Circuit
2.1-KCL
1. Use the DMM to measure the resistance in each resistor by placing the leads in parallel with the resistor.
2. Build the circuit shown in Figure 2 on a prototyping breadboard.
3. Verify that the DC Power Supply is within 0.1V of the stated voltage (10V).
4. Using the DMM, measure and record the voltage drop across R5 by placing the leads in parallel with the resistor.
5. Using the DMM, measure and record the current through R5 by placing the leads in series with the resistor.
6. Remove R5 and verify the the circuit looks like the circuit shown in Figure 3. 
7. Measure and record the currents I1, I2, and I3 without R5 in the circuit using the DMM. Make sure to take into account the direction of the current flows. 
2.2-KVL
1. Begin with R5 still removed.
2. Measure and record the voltage drop across all resistors (R1, R2, R3, and R4) using the DMM.
2.3-Thevenin
1. Thevenin's Theorem states that all linear circuits can be expressed with one equivalent voltage source and one equivalent resistance.
2. Calculate RTH, VTH, IN, VL, and IL using the previously measured values for R1, R2, R3, and R4. 
3.Compare with previously measured results for IL and VL.

# Test Results
The results obtained for step 1 of this lab are shown in the table below.

**Table 1-Resistor Values Table**
|Color Code|Expected Value (&Omega;)|Maximum Value (&Omega;)|Minimum Value (&Omega;)|Measured Value (&Omega;)|
|----------|----------|----------|----------|----------|
|Red-Red-Gold-Gold|2.2+/-5%|2.31|2.09|2.2|
|Brown-Black-Brown-Gold|100+/-5%|105|95|99|
|Red-Red-Orange-Gold|3.3k+/-5%|3.465k|3.135k|3.3k|
|Red-Red-Green-Gold|2.2x10^6+/-5%|2.31x10^6|2.09x10^6|2.22x10^6|
   
2. The results obtained for step 2 of this lab are shown in the table below.

**Table 2-Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|100|x|No|
|0.001|0.0041|Yes|
|2.2x10^-5|4.1x10^-4|No|
|1|1.25|Yes|

3. The results obtained for step 3 of this lab are shown in the table below.

**Table 3-Voltages Connected to Power Supply**
|Expected Value (V)|Measured Value (V)|3.3/5V Output (V)|12V Output (V)|
|----------|----------|----------|----------|
|+1.5|1.503|5.18|11.99|
|+7|7.0|5.18|11.99|
|+12|12.0|5.18|11.99|

4. The results obtained for step 4 of this lab are shown in the table below.

**Table 4-Voltages Connected to Power Supply**
|Method of Measurement|Measured Amplitude (V)|Measured Frequency (kHz)|
|----------|----------|----------|
|Counting Squares|6.25|2.1|
|Moveable Cursors|6.56|2.27|
|Measurement Features|6.5|2.26|
|Fluke DMM|4.38|2.26|

# Discussion
We were able to determine that all resistors fell within the tolerance as shown in Table 1. We initially found that Resistor 1 did not fall within the tolerance due to the resistance in the cables of the DMM. However, after finding the resistance in the cables by connecting the leads of the DMM, we found that Resistor 1 fell within the tolerance. We also found that the electrolytic capacitor was unable to be measured using the DMM. We estimated it to be 1*10^-4 F, however, the DMM displayed an "Out of Range" message. We were able to determine that the meter on the D.C. Power Supply was approximately the same value that was measured by the DMM as shown in Table 3. However, we attributed this almost negligible difference to resistances in the cables of the DMM. The function generator was set to produce a 2kHz sine wave and was observed via oscilloscope. The amplitude and frequency of the sine wave were measure 4 ways, as outlined in Test Procedures. We found that the frequency measurement was relatively consistent (approximately 2.2 kHz). Methods 1-3 of measuring the amplitude of the sine wave were similar, but method 4 resulted in a slightly different value. The DMM uses RMS or root mean square to calculate amplitude. This means that the measured amplitude was divided by the square root of two, which resulted in a slightly lower value of 4.38V.

# Conclusion
In summary, all of the resistors fell in tolerance after taking into account the resistance in the cables of the DMM. Two of the four capacitors were measured to be what they were estimated to be. Capacitor 1 displayed an "out of range" message on the DMM when the measurement was taken. We discovered that the D.C. Power Supply supplies approximately the voltage and current that it is set to. We used four methods to determine the amplitude and frequency and found that the four methods produced similar measurements. Three of the four methods used to measure amplitude produced similar measurements with the other producing a smaller amplitude due to RMS. We found that using the measurement features on the oscilloscope was the most efficient way to measure amplitude and frequency.