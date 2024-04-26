## Overview

The alarm system works by outputting alarm codes on the data network through a Memory unit. Alarm Receivers then decipher the code and activate lights/speakers. The alarm code consists of a whole number, representing the alarm color, and a fractional number, representing the alarm sound. Take for example code 4.23, the whole number (4) represents a color of Red. The number after the decimal (23), represents the sound file for Low Power. These values can be written to lights and speakers for audio/visual indicators of monitored conditions.

*Note: The Alarm System has been adapted from a system used by CowsAreEvil.*

### Alarm Sound Codes: 

* StormIncoming 18
* Low Power: 23
  
### Alarm Color Codes:

* Red: 4
* Yellow: 5
* Green: 2
* Blue: 0
* Orange: 3

### Decipher Alarm codes

    l r0 'Alarm Code' # ex:4.23
    Trunc r1 r0 # gives color code
    sub r0 r0 r1 # gives sound code