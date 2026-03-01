# Laboratory 5 – Let’s Switch: Transistors as Switches

BAE 305
Group Members: Grace Benton and Daniel Day
Date Submitted: March 2, 2026

## Introduction

The purpose of this laboratory was to investigate the behavior of diodes and bipolar junction transistors (BJTs), specifically using the TIP31C transistor as a switching and current-control device. The lab compared a direct LED-switch circuit to transistor-controlled circuits, and then extended the transistor application to variable LED brightness and motor speed control.Multiple circuits were constructed and tested. Voltages were measured at key test points and used to calculate base current (IB), collector current (IC), transistor gain (β), and collector-emitter voltage (VCE). Results showed that the transistor effectively acts as a low-voltage switch when saturated and allows control of higher-current loads such as motors. The experimental gain values and voltage drops were consistent with expected transistor behavior.

## Methods
1. Measured the actual resistance of each resistor using the DMM and recorded the values in Table 1.
2. Set the DC power supply to 5V and verified the output voltage before connecting to the circuit.

### Part 1 – LED Driving Circuits
1. Circuit 1 – LED Directly Connected to Switch
2. Built the circuit shown in Figure 3 on the breadboard: LED connected in series with the 270Ω resistor, slide switch connected in series with the LED circuit, circuit connected to 5V supply.
3. Connected the black (common) DMM probe to ground (T4) at a point closest to the switch terminal to avoid small voltage drops.
4. With the switch in the ON position: measured voltages at test points T1, T2, and T3 (with respect to ground).Recorded voltages in Table 2.
5. With the switch in the OFF position, measured voltages at the same test points. Recorded voltages in Table 2.
6. Calculated voltage drops across: R1, LED1, S1, these were calculated from measured node voltages.
7. Calculated current through the LED using Ohm’s Law: I = V_R1 / R1. Only the known resistor (R1) was used to calculate current. The LED voltage drop was NOT used.

Part 1 Circuit 2 – LED Driven by Transistor

1. Built the circuit shown in Figure ?: Connected TIP31C transistor properly (collector, base, emitter), connected R2 (1kΩ) between switch and transistor base, connected R1 (270Ω) in series with the LED at the collector, connected T7 to 5VDC output and T1 to main output, connected DMM common probe to ground (T4).
2. With the switch ON, measured voltages at: T2, T3, T5, T6, recorded values in Table 3. 
3. With the switch off, repeated measurements, Recorded in Table 3.
4. Calculated voltage drops across: R1, LED1, R2, S1. Calculated: collector current (IC) using voltage across R1, base current (IB) using voltage across R2, Gain using: Gain = IC / IB, determined VCE and compared it to the datasheet saturation voltage.

Part 1 Circuit 3 – Variable LED Control

1. Built the circuit shown in Figure 5. Replaced fixed base resistor control with 1kΩ potentiometer, ensured correct wiring of transistor and LED.
2. Connected DMM common probe to ground (T4).
3. Adjusted potentiometer to find: Dim LED condition lowest T6 voltage where LED is barely visible, bright LED condition lowest T6 voltage where LED reaches full brightness, brightness was confirmed by monitoring voltage at T2.
4. Selected two intermediate voltage values between dim and bright settings, for each of the four conditions Dim, Mid 1, Mid 2, Bright, we measured voltages at: T2, T3, T5, T6. Recorded in Table 4.
5. Calculated voltage drops across, R1, LED1, R2.
6. Calculated, Collector current (IC) using R1, base current (IB) using R2, Gain (IC / IB).
7. Created four graphs for the lab report:

IB vs VT6

IC vs VT6

Gain vs VT6

VCE vs VT6

Part 2 – Motor Driving Circuit (Figure 6)
5. Circuit 4 – Controlling Motor Current and Speed

Modified the circuit shown in Figure 5 by:

Replacing LED with motor.

Replacing R1 with 2.2Ω resistor.

Adding NTE 125 diode across motor terminals for back-EMF protection.

Verified proper orientation of the protection diode.

Connected DMM common probe to ground (T4).

Adjusted potentiometer to determine:

Slow Motor setting (lowest T6 voltage where motor just begins to move).

Fast Motor setting (lowest T6 voltage where motor appears to reach full speed).

Speed was monitored by observing voltage at T2.

Selected two intermediate voltage values between slow and fast settings.

For each condition (Slow, Mid 1, Mid 2, Fast):

Measured voltages at:

T2

T3 (VCE)

T5 (VBE)

T6

Recorded values in Table 5.

Calculated voltage drops across:

R1 (2.2Ω)

Motor (M1)

R2

Calculated:

Collector current (motor current, IC) using R1.

Base current (IB) using R2.

Gain (IC / IB).

Compared motor VCE values to LED circuit VCE values.

Created four graphs:

IB vs VT6

IC vs VT6

Gain vs VT6

VCE vs VT6

## Discussion

Discussion Question 1
The LED current in the transistor-driven circuit (11.04 mA) is very similar to the direct-switch circuit. However, the transistor allows control without large mechanical switching current.

Discussion Question 2
Measured VCE = 0.007V, much smaller than 1.2V from datasheet. This confirms operation in saturation. The transistor is acting as a near-ideal switch.

Discussion Question 3
Motor fast setting VCE = 1.78V. This is significantly higher than LED circuit VCE. This indicates higher load current prevents deep saturation.

Discussion Question 4
Motor fast current = 64.5 mA
LED current ≈ 11 mA

Motor draws ~6× more current than LED.

Since the switch is rated 200mA, technically it could handle 64.5 mA. However:

Motor generates inductive spikes

Switch wear would increase

Transistor provides safer controlled switching

Therefore, transistor switching is preferred.

## Conclusion

This laboratory demonstrated how BJTs function as both current amplifiers and electronic switches. When saturated, the transistor exhibits very low VCE and behaves nearly like a closed switch. The LED circuit confirmed saturation behavior with VCE ≈ 0V, while the motor circuit showed increased VCE due to larger load demands.

The experiment reinforced that current must always be calculated using a known resistance and Ohm’s Law. Additionally, the relationship between IB, IC, and gain was clearly observed as base voltage was varied. Transistors provide safe and efficient switching for higher current loads and are essential components in practical circuit design.