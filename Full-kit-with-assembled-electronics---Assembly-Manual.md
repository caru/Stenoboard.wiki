### Step 1 - Check that nothing is missing
Parts:
* 1x Left frame
* 1x Right frame
* 2x Consonants keys
* 2x Vowels keys
* 2x Number keys
* 4x Pre-assembled PCBs
* 1x Arduino Leonardo
* 1x White alarm cable
* 19x Female to Female header cable
* 2x 7 pins Stackable Bend Male Headers
* 20x Self-threading screws (2,9mm x 13mm)
* 4x Self-threading screws (2,9mm x 9mm)
* 3x Self-threading screws (2,9mm x 6mm)
* 1x Anti-slip pad

![Kit content](https://s3.amazonaws.com/utopen/img/wiki/assembled_electronics/f00.jpg)

### Step 2 – Connect Main Right PCB to Arduino
Parts:
* Main Right PCB
* Arduino
* 13x Male to Female header cables
* 2x 7 pins Stackable Bend Male Headers

To do:
* If you place the Main Right PCB in front of you, you can see a 13 pins headers on the top right.
Pins are enumerated from 0 to 12, starting from the left.
* Connect Arduino to the Main Right PCB according to the following table:

Arduino pin | Main Right pin
--- | ---
GND | 12
13  | 0
12  | 1
11  | 2
10  | 3
9 | 4
8 | 5
7 | 6
6 | 7
5 | 8
4 | 9
**3** | **11***
2 | 10

**Note the pattern change of the pin number for the Main Right PCB*

**Warning: failing to correctly connect the PCBs according to the previous table may result in
permanent damage to Arduino.**

### Step 3 – Connect Main Left PCB to Left Vowels PCB
Parts:
* Main Left PCB
* Vowels PCB
* 3x Female to Female header cables

To do:
* If you place the Main Left PCB in front of you, you can see a 3 pins headers on the bottom right.
Pins are enumerated from 0 to 2, starting from the left.
Similarly, on the Vowels PCB, you can see a 3 pins headers on the top, and pins are enumerated
from 0 to 2, starting from the left.
* Connect the Main Left PCB to the Vowels PCB according to the following table:

Main Left pin | Left Vowels pin
--- | ---
0 | 0
1 | 1
2 | 2

**Warning: failing to correctly connect the PCBs according to the previous table may result in
permanent damage to Arduino.**

### Step 4 – Connect Main Left PCB to Left Vowels PCB
Parts:
* Main Right PCB
* Right Vowels PCB
* 3x Female to Female header cables

To do:
* Connect the Vowels PCB to the Main Right PCB according to the following table:

Main Right pin | Right Vowels pin
--- | ---
0 | 0
1 | 1
2 | 2

**Warning: failing to correctly connect the PCBs according to the previous table may result in
permanent damage to Arduino.**

### Step 5 – Connect Main Left PCB to Main Right PCB
Parts:
* Main Right PCB
* Main Left PCB
* 1x White Alarm cable
* 8x Self-threading screws (2,9mm x 13mm)

To do:
* If you place the Main Left PCB in front of you, you can see a 11 pins headers on the top right. Pins
are enumerated from 0 to 10, starting from the left.
Similarly, on the Main Right PCB, you can see a 11 pins headers on the top left, and pins are
enumerated from 0 to 10, starting from the left.
* Connect the two PCBs with the white alarm cable according to the following table:

Main Left pin | Main Right pin
--- | ---
0 | 0
1 | 1
2 | 2
3 | 3
4 | 4
5 | 5
6 | 6
7 | 7
8 | 8
9 | 9
10 | 10

**Warning: failing to correctly connect the PCBs according to the previous table may result in
permanent damage to Arduino.**