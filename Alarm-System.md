## Overview

The alarm system works by outputting alarm codes on the data network through a Memory unit. Alarm Receivers then decipher the code and activate lights/speakers. The alarm code consists of a whole number, representing the alarm color, and a fractional number, representing the alarm sound. Take for example code 4.23, the whole number (4) represents a color of Red. The number after the decimal (23), represents the sound file for Low Power. These values can be written to lights and speakers for audio/visual indicators of monitored conditions.

*Note: The Alarm System has been adapted from a system used by CowsAreEvil.*
  
### Alarm Color Codes:

<html>
<body>
<!--StartFragment-->

Value | Color
-- | --
0 (or lower) | ![#ff0000](https://placehold.it/18/2645B6?text=) Blue 
1 | ![#ff0000](https://placehold.it/18/959698?text=) Grey
2 | ![#ff0000](https://placehold.it/18/15D121?text=) Green
3 | ![#ff0000](https://placehold.it/18/FE980A?text=) Orange
4 | ![#ff0000](https://placehold.it/18/FE0A0A?text=) Red
5 | ![#ff0000](https://placehold.it/18/FCDB08?text=) Yellow
6 | ![#ff0000](https://placehold.it/18/FFFFFF?text=) White
7 | ![#ff0000](https://placehold.it/18/000000?text=) Black
8 | ![#ff0000](https://placehold.it/18/4A320E?text=) Brown
9 | ![#ff0000](https://placehold.it/18/727F45?text=) Khaki
10 | ![#ff0000](https://placehold.it/18/E22F82?text=) Pink
11 (or higher) | ![#ff0000](https://placehold.it/18/C730E1?text=) Purple

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

### Alarm Sound Codes: 

<html>
<body>
<!--StartFragment-->


Sound Name | Mode Value | Looping | Description
-- | -- | -- | --
None | 0 | - |  
Alarm2 | 1 | Yes | Klaxon 1
Alarm3 | 2 | Yes | Klaxon 2
Alarm4 | 3 | Yes | Fast rising beeps 1
Alarm5 | 4 | Yes | Eerie slow beeps
Alarm6 | 5 | Yes | Ringing and rising beeps
Alarm7 | 6 | Yes | Fast monotone beeps
Music1 | 7 | Yes | Epic
Music2 | 8 | Yes | Funky
Music3 | 9 | Yes | Calm
Alarm8 | 10 | Yes | Klaxon 4
Alarm9 | 11 | Yes | Fast rising beeps 2
Alarm10 | 12 | Yes | Air raid siren
Alarm11 | 13 | Yes | Rising whoops
Alarm12 | 14 | Yes | Dial up sounds
Danger | 15 | No (Repeats 3x) | Male voice
Warning | 16 | No (Repeats 3x) | Male voice
Alert | 17 | No (Repeats 3x) | Male voice
StormIncoming | 18 | No | Male voice
IntruderAlert | 19 | No | Male voice
DePressurising | 20 | No | Male voice
Pressurising | 21 | No | Male voice
AirlockCycling | 22 | No | Male voice
Power Low | 23 | No | Male voice
System Failure | 24 | No | Male voice
Welcome | 25 | No | Male voice "Welcome enjoy your stay"
MalfunctionDetected | 26 | No | Male voice
HaltWhoGoesThere | 27 | No | Male voice
FireFireFire | 28 | No (Says Fire 3x) | Male voice
One | 29 | No | Male voice
Two | 30 | No | Male voice
Three | 31 | No | Male voice
Four | 32 | No | Male voice
Five | 33 | No | Male voice
Floor | 34 | No | Male voice
RocketLaunching | 35 | No | Male voice
LiftOff | 36 | No | Male voice
TraderIncoming | 37 | No | Male voice "Trader vessel incoming"
Trader Landed | 38 | No | Male voice "Trader vessel landed"
PressureHigh | 39 | No | Male voice "Warning pressure high"
PressureLow | 40 | No | Male voice "Warning pressure low"
TemperatureHigh | 41 | No | Male voice "Warning temperature high"
TemperatureLow | 42 | No | Male voice "Warning temperature low"
PollutantsDetected | 43 | No | Male voice "Warning pollutants detected"
HighCarbonDioxide | 44 | No | Male voice "Warning high CO2 levels detected"
Alarm1 | 45 | Yes

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

### Decipher Alarm codes

    l r0 'Alarm Code' # ex:4.23
    Trunc r1 r0 # gives color code
    sub r0 r0 r1 # gives sound code