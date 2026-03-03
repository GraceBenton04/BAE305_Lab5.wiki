# Laboratory 5 – Let’s Switch: Transistors as Switches

BAE 305
Group Members: Grace Benton and Daniel Day
Date Submitted: March 2, 2026

## Introduction

The purpose of this laboratory was to investigate the behavior of diodes and bipolar junction transistors (BJTs), specifically using the TIP31C transistor as a switching and current-control device. The lab compared a direct LED-switch circuit to transistor-controlled circuits, and then extended the transistor application to variable LED brightness and motor speed control. Multiple circuits were constructed and tested. Voltages were measured at key test points and used to calculate base current (Ib), collector current (Ic), transistor gain (β), and collector-emitter voltage (VCE). Results showed that the transistor effectively acts as a low-voltage switch when saturated and allows control of higher-current loads such as motors. The experimental gain values and voltage drops were consistent with expected transistor behavior.

## Methods

1. Measured the resistance of each resistor using the DMM and recorded the values in Table 1.
2. Set the DC power supply to 5V and verified the output voltage with the DMM.

### Part 1 – LED Driving Circuits

Part 1 Circuit 1 – LED Directly Connected to Switch

1. Built the first circuit on the breadboard putting a LED connected in series with the 270Ω resistor, slide switch connected in series with the LED circuit, circuit connected to 5V supply.
2. Connected the black DMM lead to ground at T4, to avoid small voltage drops.
3. With the switch in the ON position: measured voltages at test points T1, T2, and T3 with respect to ground, T4.
4. With the switch in the OFF position, measured voltages at the same test points. 
5. Calculated voltage drops across: R1, LED1, S1, these were calculated from measured node voltages. To find the voltage drop across a component we subtracted the voltage at the node on one side of the component from the voltage at the node on the other side. For example, V(R1)=V(T2)-V(T1). 
6. Calculated current through the LED using Ohm’s Law: I = V(R1)/R1, using the measured values for R1 and V(R1). Recorded all measured and calculated values in Table 2.

Part 1 Circuit 2 – LED Driven by Transistor

7. To build the second circuit the TIP31C transistor was properly connected by, connecting R2 1kΩ between the switch and the transistor base, connected R1 270Ω in series with the LED at the collector, and connected the emitter of the transistor to the ground at T4. Then connected T7 and T1 to 5VDC output.
8. With the switch ON, measured voltages at: T2, T3, T5, T6, recorded values in Table 3. To measure the voltages the black lead of the DMM stayed connected to the ground at T4 while the red lead moved to the node being measured. 
9. With the switch off, repeated measurements, Recorded in Table 3.
10. Calculated voltage drops across: R1, LED1, R2, S1. Calculated the collector current using using Ic=V(R1)/R1, base current using Ib=V(R2)/R2, Gain using β=Ic/Ib, determined VCE and compared it to the datasheet saturation voltage.

Part 1 Circuit 3 – Variable LED Control

11. To build the next circuit we replaced fixed base resistor control with 1kΩ potentiometer, ensured correct wiring of transistor and LED.
12. Adjusted potentiometer to find the Dim LED condition lowest T6 voltage where LED is barely visible, bright LED condition lowest T6 voltage where LED reaches full brightness, brightness was confirmed by monitoring voltage at T2.
13. Selected two intermediate voltage values between dim and bright settings, for each of the four conditions Dim, Mid 1, Mid 2, Bright.
14. Followed the same process to measure the voltages at the test points at T2, T3. Recorded in Table 4.
15. Calculated voltage drops across, R1, LED1, R2 using the same formulas as stated above.
16. Using measured values calculated, collector current using Ic=V(R1)/R1, base current using Ib=V(R2)/R2, and Gain by β=Ic/Ib. 
17. Created four graphs, Ib vs VT6, Ic vs VT6, Gain vs VT6, Vce vs VT6 using excel scatter plot.

### Part 2 – Motor Driving Circuit
 
1. To build circuit 4 we modified the pervious circuit by, replacing LED with motor, replacing R1 with 2.2Ω resistor, adding NTE 125 diode across motor terminals for back-EMF protection. Verified proper orientation of the protection diode.
2. Connected DMM common probe to ground, T4.
3. Adjusted potentiometer to determine, slow motor setting lowest T6 voltage where motor just begins to move, fast motor setting, lowest T6 voltage where motor appears to reach full speed, speed was monitored by observing voltage at T2. Selected two intermediate voltage values between slow and fast settings.
4. For each condition, slow, mid 1, mid 2, fast, measured voltages at, T2, T3, T5, T6. To measure these voltages followed the same process as done in part 1. Recorded values in Table 5.
5. Calculated voltage drops across, R1, motor, R2 still following the same formulas used in part 1.
6. Using measured calculated, motor current Ic=V(R1)/R2, base current using Ib=V(R2)/R2, Gain using β=Ic/Ib.
7. Compared motor VCE values to LED circuit VCE values.
8. Created four graphs, IB vs VT6, IC vs VT6, Gain vs VT6, VCE vs VT6 using excel scatter plot. 

## Results 
Resistor (ohms) | Measured
-- | --
2.2 | 3
270 | 267.7
1000 | 986
<caption> Table 1 </caption>
The above table shows the measured resistances of each resistor. For the 2.2 ohm resistor to fall within its tolerance of +-5% we had to subtract the resistance of the leads which we measured to be 0.7 ohms. The other two resistors have negligible effects from the leads and still fall within the tolerance.

![IMG_5](https://github.com/user-attachments/assets/391c86a8-319b-421d-9352-d2e99c380201)
<caption> Figure 1: An LED directly connected to a switch </caption><br><br><br>

The voltages we recorded in the circuit displayed in Figure 1 for Part 1 are displayed in Table 2. These values can be used to calculate the current <br>

Voltage (V) | Measured Switch on | Switch off | Calculated On   |
-- | -- | -- | -- |
T1 | 4.97 | 4.988 |   |
T2 | 1.995 | 4.988 |   |
T3 | 0 | 3.48 |    |
Component |   |   |
R1 | 2.98 | 0   |  | 2.975
LED Green | 2 | 0.06  |  | 1.995
S1 | 0 | 3.5  |  | 0
Current Thru   (mA) | --- | -- |  
LED Green | 18.49 | 0.01 |  11.1
<caption> Table 2 </caption> <br>
<br>

![IMG_4](https://github.com/user-attachments/assets/87452864-27f4-4dd9-b0bb-6743cd8367de)
<caption> Figure 2: Controlling LED Current Using a Transistor. </caption>
<br><br><br>

The voltages recorded from the transistor circuit, shown in Figure 2, are recorded in Table 3.

Test Point | V Switch on | V Switch off | Calculated
-- | -- | -- |
T2 | 1.999 | 4.988 |
T3(Vce) | 0.007 | 3.48 |
T5(Vbe) | 0.671 | 0.005 |
T6 | 4.988 | 0.03 |
Component |   |   |
R1 | 2.96 | 0 | 2.989
LED Green | 1.995 | 0.62  | 1.992
R2 | 4.292 | 0 | 4.317
S1 | 0 | 4.528  | 0
Current (mA) | Current thru Switch on | Current thru off | 
LED Green(Ic) | 11.04 | 0.01 | 11.05
R2(Ib) | 4.35 | 0.01 | 4.35
<caption> Table 3 </caption> <br><br>

![IMG_2](https://github.com/user-attachments/assets/557b7182-6dff-408e-97f8-ea539dd8f138)
<caption> Figure 3: Controlling LED Current Using a Transistor. </caption>
<br><br><br>

The Voltages recorded in Table 4 are those measured from the circuit shown in Figure 3. The following equations were used; 
IC=V(R1)/R1  IB=V(R2)/R2   β=IC/IB	​



Test Point | V (LED dim) | V LED Mid 1 | V LED Mid 2 | Bright | Calc V (LED dim) | Calc V LED Mid 1 | Calc V LED Mid 2 | Calc Bright
-- | -- | -- | -- | -- | -- | -- | -- | --
T2 | 4.48 | 4.09 | 2.138 | 2.01 |   |   |   |  
T3(Vce) | 2.57 | 2.17 | 0.141 | 0.018 |   |   |   |  
T5(Vbe) | 0.356 | 0.55 | 0.584 | 0.623 |   |   |   |  
T6 | 0.544 | 0.563 | 0.641 | 1.824 |   |   |   |  
Component |   |   |   |   |   |   |   |  
R1 | 4.97 | 0.862 | 2.836 | 2.97 | 0.508 | 0.88 | 2.832 | 2.978
LED1 | 0.01 | 1.924 | 1.989 | 1.993 | 1.91 | 1.92 | 1.997 | 1.992
R2 | 0.08 | 0.012 | 0.058 | 1.2 | 0.188 | 0.013 | 0.057 | 1.201
(mA) | Thru Dim | Thru Mid1 | Thru Mid2 | Thru Bright |   |   |  
LED1 (Ic) | 18.5656 | 32.2 | 10.594 | 11.095 |
R2 (Ib) | 8.114E-03 | 1.22E-03 | 5.88E-03 | 
Gain (Ic/Ib) | 228.82051 | 264.5785 | 180.0971 | 
<caption> Table 4 </caption> <br><br>

<img width="756" height="454" alt="image" src="https://github.com/user-attachments/assets/cce6da9b-c268-4b68-8d8b-6b3a05d84a7c" />
<img width="755" height="454" alt="image" src="https://github.com/user-attachments/assets/52d8fd82-170f-42a2-a05c-06be2632ff3b" />
<img width="756" height="453" alt="image" src="https://github.com/user-attachments/assets/9a138831-2199-40d9-a09b-485ce787d12e" />
<img width="755" height="453" alt="image" src="https://github.com/user-attachments/assets/b0700ba6-2e67-42a1-a8c9-3f267ef3fb20" />
<br>

![IMG_1](https://github.com/user-attachments/assets/de8ec697-b1cd-4f8f-b00f-23010daabfb7)
<caption> Figure 4: Controlling Motor Current and Speed using a Transistor. </caption>
<br><br>

The voltages recorded in Table 5 are from the circuit shown in Figure 4. The following equations were used; 
IC=V(R1)/R1  IB=V(R2)/R2   β=IC/IB	<br>

Voltage (V) | Slow | Mid 1 | Mid 2 | Fast | Calc    Slow | Calc Mid 1 | Calc Mid 2 | Calc Fast
-- | -- | -- | -- | -- | -- | -- | -- | --
T2 | 2.84 | 4.85 | 4.825 | 4.814 |   |   |   |  
T3(Vce) | 2.6 | 1.951 | 0.891 | 1.78 |   |   |   |  
T5(Vbe) | 0.612 | 0.619 | 0.629 | 0.634 |   |   |   |  
T6 | 0.778 | 0.793 | 0.808 | 0.929 |   |   |   |  
Components |   |   |   |   |   |   |   |  
R1 | 0.125 | 0.128 | 0.129 | 0.149 | 0.24 | 2.899 | 3.934 | 3.034
M1 | 2.19 | 2.93 | 4.02 | 4.656 | 2.715 | 4.722 | 4.696 | 4.665
R2 | 1.66 | 0.176 | 0.179 | 0.293 | 0.166 | 0.174 | 0.179 | 0.295
mA | Thru Current |   |   |   |   |   |  
M1 (Ic) | 41.666667 | 42.66667 | 43 | 49.66667 |   |   |   |  
R2 (Ib) | 1.68357 | 0.178499 | 0.181542 | 0.29716 |   |   |   |  
Gain (Ic/Ib) | 24.748996 | 239.0303 | 236.8603 | 167.1377 |   |   |   |  
<caption> Table 5 </caption>

<img width="766" height="453" alt="image" src="https://github.com/user-attachments/assets/9a576830-89cb-4ffe-831b-ad1f1477f3f2" />
<img width="756" height="453" alt="image" src="https://github.com/user-attachments/assets/074f00cf-8857-4ca5-bcb8-ad65c0f82403" />
<img width="766" height="453" alt="image" src="https://github.com/user-attachments/assets/83d772b7-61e0-42c4-9994-f124c6f963e0" />
<img width="755" height="454" alt="image" src="https://github.com/user-attachments/assets/099c8be4-2532-49a6-b287-43e2359d2749" />
<br>



## Discussion

Discussion Question 1
The LED current in the transistor-driven circuit (11.04 mA) is within 1% of the direct-switch circuit. However, the transistor allows control without large mechanical switching current.

Discussion Question 2
Measured VCE = 0.007V, much smaller than 1.2V from datasheet. This confirms operation in saturation. The transistor is acting as a near-ideal switch.

Discussion Question 3
Motor fast setting VCE = 1.78V. This is significantly higher than LED circuit VCE. This indicates that higher load current prevents deep saturation.

Discussion Question 4
Motor fast current = 64.5 mA, LED current ≈ 11 mA, Motor draws ~6× more current than LED. Since the switch is rated 200mA, technically it could handle 64.5 mA. However: The Motor generates inductive spikes, Switch wear would increase, Transistor provides safer controlled switching, Therefore, transistor switching is preferred.

## Conclusion

This laboratory demonstrated how BJTs function as both current amplifiers and electronic switches. When saturated, the transistor exhibits very low VCE and behaves nearly like a closed switch. The LED circuit confirmed saturation behavior with VCE ≈ 0V, while the motor circuit showed increased VCE due to larger load demands. The experiment reinforced that current must always be calculated using a known resistance and Ohm’s Law. Additionally, the relationship between IB, IC, and gain was clearly observed as base voltage was varied. Transistors provide safe and efficient switching for higher current loads and are essential components in practical circuit design.



