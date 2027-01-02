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

- Dial **down** the Signal Generator to replicate a **cold** temperature condition in the house
- Thermostat sends an **ON** signal based on a temperature setpoint that we entered on the HMI
- Wait 5 seconds
- Inducer motor kicks **ON**
- Wait 10 seconds
- Pressure Switch **1** activates
- Wait 5 seconds
- Pressure Switch **2** activates
- Wait 5 seconds
- Ignition device turns **ON** (glows)
- Wait 5 seconds
- Gas valve **opens**
- Wait 5 seconds
- Fire is **ignited** in the heat exchanger (kaboom!)
- Wait 5 seconds
- Ignition device turns **OFF**
- Wait 10 seconds
- Main Blower motor kicks **ON** to heat the house
- Dial **up** the Signal Generator to replicate a **warm** temperature condition in the house
- Thermostat sends an **OFF** signal based on a temperature setpoint that we entered on the HMI
- Wait 5 seconds
- Gas Valve **closes**
- Wait 5 seconds
- Fire in the heat exchanger goes **out**
- Wait 5 seconds
- Inducer motor turns **OFF**
- Wait 10 Seconds
- Main Blower motor turns **OFF**
- Wait 5 seconds
- Thermostat continues to **monitors** for temperature changes from the Signal Generator
- Repeat from the top!

### NOTES 

The timing I use is arbitrary and may not reflect real-world settings.

Visual feedback such as lights, indicators, flames, glowing device, spinning motors/fans, energized wiring and other special effects **are required** for this exercise.

>Remember, you are building this interface for a very important (paying) client, so make it look spectacular!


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
