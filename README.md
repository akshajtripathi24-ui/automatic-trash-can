# 🗑️ Automatic Trash Can

**🌐 [Project page](https://akshajtripathi24-ui.github.io/automatic-trash-can/): wave at the trash can in your browser and watch this code run line by line.**

My very first project: the OG! Bring your hand close and the lid opens by itself, so you never touch a germy lid.
An Arduino Uno, an HC-SR04 ultrasonic sensor and a servo, in 48 lines of code.
📺 On my YouTube channel: *DIY Automatic Trash Can! Using Arduino & Ultrasonic Sensor*.

## Get the code
```bash
git clone https://github.com/akshajtripathi24-ui/automatic-trash-can.git
```
Or press **Code › Download ZIP** at the top of this page.

## The code: three versions
| Folder | What it is |
|---|---|
| [`automatic_trash_can/`](automatic_trash_can/automatic_trash_can.ino) | ✅ **Use this one.** The fixed code: the lid starts closed. |
| [`automatic_trash_can_original/`](automatic_trash_can_original/automatic_trash_can_original.ino) | Exactly the code from my video, with the line 18 bug (see the build log). |
| [`automatic_trash_can_upgrade/`](automatic_trash_can_upgrade/automatic_trash_can_upgrade.ino) | The lid stays open while your hand is there, and closes 5 s after it's gone. |

```
automatic-trash-can/
├── automatic_trash_can/            ✅ the fixed code (use this one)
├── automatic_trash_can_original/   the code from my video
├── automatic_trash_can_upgrade/    stays open while your hand is there
├── images/                         wiring and how-it-works diagrams
└── tools/                          run the code on a computer, and compile it for an Uno
```

The fixed code is the original with one line changed:
```diff
-  myServo.write(150);  // Set to 150 degrees as the closed position
+  myServo.write(0);    // 0 degrees = closed, the same as in loop()
```

## Parts
- Arduino Uno + USB cable: [Arduino Uno Rev3 ↗](https://store-usa.arduino.cc/products/arduino-uno-rev3)
- HC-SR04 ultrasonic sensor: [HC-SR04 ↗](https://www.amazon.com/dp/B01COSN7O6)
- A servo motor (like an SG90): [SG90 servo ↗](https://www.amazon.com/dp/B07MLR1498)
- A breadboard and about 9 jumper wires: [Breadboard ↗](https://www.amazon.com/dp/B01EV6LJ7G) · [Jumper wires ↗](https://www.amazon.com/dp/B01EV70C78)
- Cardboard, and tape or hot glue (hot glue with an adult)

*Links: the official page for Raspberry Pi, Arduino and Adafruit parts. Every other link goes to one specific product that I checked. All of them are solder-free: the modules come with their pins already soldered on, and everything plugs in. Another brand with the same part number works too.*

### 🧰 Or buy it as a kit
- [ELEGOO UNO R3 Most Complete Starter Kit ↗](https://www.amazon.com/dp/B01CZTLHGE): an Uno-compatible board, breadboards, jumper wires, LEDs, resistors, buttons, an ultrasonic sensor, a servo, a PIR sensor, a joystick, a keypad, buzzers, a relay, photoresistors and a breadboard power module, and more.

**Still to get on top of the kit:** some cardboard, and tape or hot glue.

*Kits change what's inside from time to time, so check the listing before you buy.*

## Wiring
![The wiring](images/wiring.svg)

| Part | Wire | Goes to |
|---|---|---|
| HC-SR04 | VCC | 5V (breadboard +) |
| HC-SR04 | Trig | pin 5 |
| HC-SR04 | Echo | pin 6 |
| HC-SR04 | GND | GND (breadboard −) |
| Servo | orange (signal) | pin 3 |
| Servo | red | 5V (breadboard +) |
| Servo | brown | GND (breadboard −) |
| Uno | 5V and GND | the breadboard's + and − rails |

Unplug the USB cable while you wire. Swapped Trig and Echo? The lid never opens.

## Upload it
1. Install the free [Arduino IDE](https://www.arduino.cc/en/software). The Servo library comes with it.
2. Open `automatic_trash_can/automatic_trash_can.ino`.
3. Pick **Tools › Board › Arduino Uno**, and your port under **Tools › Port**.
4. Press **Upload** (→).

## Build it
1. With the code running and nothing in front of the sensor, the servo sits at 0°. Push the servo's arm on so the lid is just closed. Then 150° opens it.
2. Tape the lid on at the back as a hinge, and fix the servo at the back so its arm lifts the lid.
3. Mount the sensor on the front, facing out, with nothing within 5 cm of it.
4. Hold your hand 2 to 4 cm from the sensor: the lid opens to 150°, stays open 5 seconds, then closes.

## How it works
![How it works](images/how-it-works.svg)
![How the sensor measures](images/sound.svg)

## Build log
In December 2026 I came back to my very first code to make its project page. I ran it on a computer with a pretend sensor and servo, and found these.

1. **150° meant "open" in one place and "closed" in another.** Line 18 said 150° was closed, but `loop()` opens the lid with 150°. So at every power-on it told the lid to open. With nothing in front, `loop()` says 0° 38.5 ms later: a twitch of about 24°. With the sensor unplugged, `pulseIn()` waits a full second for an echo, so the lid opens all the way for a second. **Fix:** line 18 is `myServo.write(0);`.
2. **My video and my code didn't match.** The video explains line 18 as `myServo.write(0)`, but the code said `write(150)`. **Fix:** the fixed code matches the video.
3. **Checking the code without the parts.** All three versions compile for a real Uno with no warnings (under 5 KB of its 32 KB). The real code then ran on a computer with a pretend sensor and servo, next to the project page's simulator (that check lives in the [website repo](https://github.com/akshajtripathi24-ui/akshajtripathi24-ui.github.io/tree/main/automatic-trash-can/tools)): 102 runs and 67,814 Arduino calls, every one the same, to the microsecond. Plus 18 checks of what the lid should do: 120 of 120 passed. See [`tools/`](tools/) to run it yourself, with no parts.
4. **A hand at 4 cm reads as 3 cm.** The code uses 340 m/s for sound (it's about 343 m/s in a room), and an `int` drops the decimals. **Nothing to fix:** the lid opens for anything closer than about 5.05 cm.
5. **The lid can close on your hand.** During `delay(5000)` the Arduino can't see, so it closes after 5 s even if your hand is still there, then opens again 1.1 s later. **Fix:** the upgrade closes 5 s after your hand is gone, like my Pi Smart Home.
6. **A blind spot under 2 cm.** The HC-SR04 measures 2 to 400 cm. **Fix:** hold your hand 2 to 4 cm away.

## What came next
This trash can became part of my [Pi Smart Home](https://akshajtripathi24-ui.github.io/pi-smart-home/): a Raspberry Pi 5 brain, it opens at 15 cm, closes 5 s after your hand is gone, and counts every use.

## License
[MIT](LICENSE)
