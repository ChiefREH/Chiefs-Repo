# HVAC SIMULATION

Create a PLC/HMI simulation of a simplified HVAC **Gas Heat Control System**.

## PARAMETERS

Simulate these components:

- Thermostat
- Inducer motor
- Pressure Switches
- Ignition device
- Gas valve
- Blower motor
- All wiring and ducting

A **variable setpoint input** will be required on the HMI.

A **SIGNAL GENERATOR** will be used to simulate changes in room temperature that the Thermostat will detect.

An **ANALOG INPUT MODULE** will be required for the **SIGNAL GENERATOR** Input.

**SIGNAL GENERATOR/ANALOG INPUT** signals can be either **Voltage** or **Current** based.

**Signals** will be mapped to a temperature range of **65 degrees to 85 degrees.**

Thermostat **setpoint** will be within that temperature range.



![HVAC System](Assignments-Adv-PLC-Images/Carrier-HVAC.png)


## SEQUENCE

Replicate this sequence using a PLC/HMI and Signal Generator:

1. Dial **down** the Signal Generator to replicate a **cold** temperature condition in the house
2. Thermostat sends an **ON** signal based on a temperature setpoint
3. Inducer motor kicks on for 20 seconds
4. Pressure Switches (x2) activate (one at 8 sec, the other at 14 sec)
5. Ignition device heats up (glows) for 6 seconds
6. Gas valve opens
7. Wait 3 seconds
8. Fire is ignited in the heat exchanger
9. Wait 15 seconds
10. Blower motor kicks on to heat the house
11. Dial **up** the Signal Generator to replicate a **warm** temperature condition in the house
12. Thermostat sends an **OFF** signal based on a temperature setpoint
13. 
 
**Note:** The timing I use is arbitrary and may not reflect real-world settings.


## MEME

Use the following memetic as a guide:

- "**T**ake **I**t **S**low, **I**t's **G**onna **B**low!"


**T-I-S-I-G-B**

- T: **T**hermostat calls for heat
- I: **I**nducer motor starts
- S: **S**witches for pressure close
- I: **I**gniter hot surface glows
- G: **G**as valve opens
- B: **B**lower motor kicks on

## REFERENCE

[Carrier HVAC Parts](https://www.carrier.com/residential/en/ca/products/furnaces/furnace-parts/)
