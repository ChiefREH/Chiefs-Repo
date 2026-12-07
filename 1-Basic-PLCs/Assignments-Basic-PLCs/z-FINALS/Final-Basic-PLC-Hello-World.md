# BASIC PLC FINAL PROGRAM - "HELLO WORLD"

- Create a Morse Code ticker using the **BSL and/or BSR instruction** as the primary operator
- "Stream" the phrase **"Hello World"** across the output module LEDs

## MORSE CODE

```text
H   . . . . 
E   .
L   . _ . .
L   . _ . .
O   _ _ _
W   . _ _
O   _ _ _
R   . _ .
L   . _ . .
D   _ . .
```

## SPECIFICATIONS:

- No **SQO** instructions are permitted.
- Bits must "stream" into the IO LEDs 1 letter at a time.
    - Bits cannot just "pop" into existence!
- Only 1 letter will be "on screen" at a time (first 16 bits)
- Next letter won't start until the last is pushed "off screen"

There will be no whole words on the I/O, only single letters that stream


## PARAMETERS:

- The routine will operate using SEAL-IN circuit logic.
    - In the lab, this will be aliased to a physical Push Button.
- Once started, the routine must continually loop until stop is pressed.
- Requires properly configured I/O modules for visual feedback (emulated and lab).

*Proper rung documentation is mandatory.

## VIDEO DEMONSTRATIONS:

- In Lab with Studio 5000 and CompactLogix 5380

[![Watch YouTube Video](https://img.youtube.com/vi/gNxWlzu8lcw/hqdefault.jpg)](https://youtu.be/gNxWlzu8lcw)


- Created in [Studio.Rungs.Dev](https://studio.rungs.dev/) PLC simulator

[![Watch the video](https://img.youtube.com/vi/1TJOZQSdhzs/maxresdefault.jpg)](https://youtu.be/1TJOZQSdhzs)
