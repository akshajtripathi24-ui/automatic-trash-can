# Tools: test the code without any parts

| File | What it does |
|---|---|
| `harness.cpp` + `mock/Servo.h` | Runs a real `.ino` on a computer, with a pretend HC-SR04 sensor and a pretend servo. Prints every Arduino call: microseconds, line, call, values. |
| `build-uno.sh` | Compiles a sketch for a real Arduino Uno (ATmega328P) and prints how much flash and RAM it uses. |

You need `g++` (on Windows, use WSL). Run these from the `tools` folder.

## See the line 18 bug yourself
Build the harness with the code from my video:
```bash
g++ -std=c++11 -fsingle-precision-constant -Imock -DSKETCH='"../automatic_trash_can_original/automatic_trash_can_original.ino"' harness.cpp -o harness
```
Run it for 200 ms with nothing in front of the sensor, and show only the servo commands:
```bash
./harness 200 0:none | grep write
```
You get:
```
0 18 write 150 2090
38512 44 write 0 544
177024 44 write 0 544
```
At 0 µs, **line 18** sends the servo to **150°: open**. 38.5 ms later, line 44 says 0°. That's the twitch.

Now unplug the sensor (pretend):
```bash
./harness 1100 0:unplugged | grep write
```
```
0 18 write 150 2090
1000012 44 write 0 544
```
`pulseIn()` waits 1 second for an echo that never comes, so the lid stays wide open for a whole second.

Build it again with `../automatic_trash_can/automatic_trash_can.ino` (the fixed code) and line 18 says `write 0`.

## How to run it
```bash
./harness UNTIL_MS FROM_MS:WHAT ...
```
`WHAT` is a distance in cm, `none` (nothing in front) or `unplugged`. For example, nothing there, then a hand at 3 cm from 1 s to 1.5 s, for 7 s:
```bash
./harness 7000 0:none 1000:3 1500:none | grep write
```
The columns are: microseconds since power-on, the line in the `.ino`, the call, and its values (for `write`: the angle and the pulse length in µs).

`-fsingle-precision-constant` makes `0.034` a 32-bit float, the same as on an Uno (where `double` is 32 bits), so the distances come out exactly like on the real board.

## The pretend parts
- The echo pin goes HIGH 500 µs after the trigger, for `2 × cm ÷ 0.0343` µs (sound at 343 m/s).
- Nothing in range: HIGH for 38 ms. Unplugged: `pulseIn()` waits its 1 s timeout and returns 0.
- Only `delay`, `delayMicroseconds` and `pulseIn` take time.

## Compile for a real Uno
Needs `gcc-avr`, `avr-libc` and the Arduino AVR core (`arduino-core-avr` on Debian/Ubuntu), plus the official Servo library:
```bash
git clone https://github.com/arduino-libraries/Servo /tmp/Servo
```
```bash
SERVO=/tmp/Servo/src bash build-uno.sh ../automatic_trash_can/automatic_trash_can.ino /tmp/uno
```
You get `flash 4668 bytes (of 32256), RAM 246 bytes (of 2048)`. The warnings on the first build come from the Arduino core's own files, not the sketch.

The easy way is still the Arduino IDE: see the main [README](../README.md#upload-it).
