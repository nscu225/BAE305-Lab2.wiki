# Laboratory Report for Lab 2 of BAE305 Spring 2025
# Lab 2 – For Good Measure
By: Kynady Thomas and Natalie Cupples

February 10, 2025

# Summary 
The goal of this lab was to understand basic laws (Kirchhoff's Voltage Law (KVL), Kirchhoff's Current Law (KCL), and Ohm's Law) by building and analyzing electrical circuits. To do this, we copied a series circuit diagram and soldered the wires to a breadboard, taking measurements before and after. We also made a prototype parallel circuit to verify KVL and KCL, both which can be simplified using Thevenin's and superposition theorems. By the end of this lab, we successfully built and soldered an electrical circuit and calculated/recorded data for various components.

# Materials 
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


# Test Equipment 
1. Digital Multimeter
2. DC Power Supply

# Test Procedures 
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
![](https://media-hosting.imagekit.io//88a44870a0d745ba/IMG_5573.jpg?Expires=1833839729&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=E3Ndh4fkpCXCLV8pzHlzEdc-kq2jDs9~qdRbFD8Bur8rDNwNzvlXxNNoAYavA6KJC25b0ZcKGsaUNZZtpZ2biOFBhAZIAhK6IdGmBdFC3njRpd02htB~itlt9GEFxmtJFyUVgcrq3x6-dhGH1HV1LtNJuYuQtzajjdVIS4D1uGCxZy1Tij3QX~PFhovZs3DEPsAnUABgIHScclYWU0Fs~lviSu6~BriLC-6zTm2tP-FwAxdMgt~Zx0ippYvPJ9Fr3s8Tq3Hk2y4eXZhHuEt06mqh~vROHSLBL6LxOdhCKD1JTvxQHGFektmo3vwwGIz0QjhPnQSdyK8CCvFkKYf3Vg__)
3. Verify that the DC Power Supply is within 0.1V of the stated voltage (10V).
4. Using the DMM, measure and record the voltage drop across R5 by placing the leads in parallel with the resistor.
5. Using the DMM, measure and record the current through R5 by placing the leads in series with the resistor.
6. Remove R5 and verify the the circuit looks like the circuit shown in Figure 3. 
7. Measure and record the currents I1, I2, and I3 without R5 in the circuit using the DMM. Make sure to take into account the direction of the current flows.
![](https://media-hosting.imagekit.io//dc87a5855cb24272/IMG_5574.jpg?Expires=1833839644&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=Ec8DCx-gls6SuWmMgn2FGcxyp~ed6mrj4aMFOA7ZMd0qOPfW8jDlOJ~l~I9ouaBBhuKn2GYWcDSc6DOP10zY0cpABkGvAUtR3u6wAg7wJcpnytFqyWjAa4nQ~upga8f4KdDxZu~JSD2~k~ljfDn1dXy-GQWEX50QVd5kVZhBn~lstxUlvOh6sIuEOvN-XA-A3toLHP6DFgOMvQXvcE4bq9ZRUy2IRK2VgYseOZpNORMCpPPoHg5IjS3-joxrBxAAOBQaM5VpdHtuOnVEEoUQKZW~kOMBUw0h4xVD6hDe4TyFhfefezNfHtVRdlHQbL~zwdzRWrQiedBfpE9pY5mqeg__)
2.2-KVL
1. Begin with R5 still removed.
2. Measure and record the voltage drop across all resistors (R1, R2, R3, and R4) using the DMM.
2.3-Thevenin
1. Thevenin's Theorem states that all linear circuits can be expressed with one equivalent voltage source and one equivalent resistance.
2. Calculate RTH, VTH, IN, VL, and IL using the previously measured values for R1, R2, R3, and R4. 
3.Compare with previously measured results for IL and VL.

# Test Results 
**Table 1-Resistance Through Each Resistor**

![image](https://github.com/user-attachments/assets/ef8939dd-f4a8-49d1-9879-ff9eb0ec49f9)

Table 1: Displays the measured voltage through each resistor and current through the circuit found in Objective 2 Part 1.

**Table 2-Measured Load Voltage and Current**

![image](https://github.com/user-attachments/assets/5a87a667-67d2-4c97-9238-f266439c5505)

Table 2: Displays the measured voltage across R5 and the current through R5.

**Table 3-Currents Comparison**

![image](https://github.com/user-attachments/assets/3ddd8d5d-6e5d-4de9-a1a7-6ba2d4b887b8)

Table 3: Displays the measured and calculated currents without R5 in the circuit.

**Table 4-Voltages Comparison**

![image](https://github.com/user-attachments/assets/f91ab15b-487a-40b1-8359-7c143d3bbc53)

Table 4: Displays the voltage drop across all resistors.

**Table 5-Thevenin-Norton Equivalents**

![image](https://github.com/user-attachments/assets/7ad3f752-e217-47b4-ac98-5ebb75643d19)

Table 5: Displays calculated and measured voltages, currents, and resistance using Thevenin's theorem

# Discussion
Using the measured resistors and currents, we calculated the power dissipated by each resistor. We found that Resistor 1 dissipates 0.00122 W, Resistor 2 dissipates 0.00144 W, Resistor 3 dissipates 0.00317 W, and Resistor 4 dissipates 0.000792 W. The power in is not equal to the power out. This is due to some power being dissipated through the resistance in each resistor. In addition, we found that the Thevenin current is equal to the current through the load, Resistor 5. We calculated the Thevenin current to be 1.65 mA, which is what we measured the current through the load to be.

# Conclusion
In summary, we found that the current through the load is equal to the Thevenin current. In addition, the resistors in the circuit dissipates a very small amount of power through the circuit. We also found that the measured voltages were close to the calculated values, but not equal. We attribute this to the voltage drop across each resistor. We found the same pattern with the currents across each resistor. Overall, we were able to confirm the validity of KVL laws, KCL laws, Thevenin's Theorem, and Superposition Theorem.