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

A **SIGNAL GENERATOR** will be used to simulate changes in room temperature that the Thermostat will respond to.

![HVAC System](Assignments-Adv-PLC-Images/Carrier-HVAC.png)


## SEQUENCE

1. Dial down the Signal Generator to replicate a cold temperature condition
2. Thermostat sends a signal based on a temperature setpoint
3. Inducer motor kicks on for 20 seconds
4. Pressure Switches (x2) activate (one at 5 sec, the other at 10 sec)
5. Ignition device heats up (glows)
6. Gas valve opens
7. Fire is ignited in the heat exchanger
8. Wait 15 seconds
9. Blower motor kicks on to heat the house
 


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
