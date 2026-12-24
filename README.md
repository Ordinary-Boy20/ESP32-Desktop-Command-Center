# ESP32 Desktop Command Center

A desk gadget built on an ESP32 and a 0.96-inch OLED. The home screen shows the time, date, temperature and humidity. Five buttons open a menu with a clock, a Pomodoro timer, a room monitor, a distance scanner and a motion detector.

![Breadboard build with the ESP32, OLED, five buttons and DHT11](images/breadboard.jpg)

<img src="images/dashboard.jpg" alt="Home screen showing time, date, temperature and humidity" width="300">

*The photos show an earlier build, before the ultrasonic and PIR sensors were fitted.*

## Features

| Screen | What it does |
|---|---|
| Dashboard | Time and date from NTP, temperature, humidity and Wi-Fi status |
| Clock | 12-hour clock with the date |
| Pomodoro timer | 1 to 180 minutes, in steps of 1 or 5, with start, pause and a buzzer at the end |
| Temperature | DHT11 reading every 2 seconds |
| Distance scanner | HC-SR04 reading with smoothing, a bar graph and a buzzer that speeds up below 10 cm |
| Motion detector | PIR status, with a 30-second warm-up message |

It also works without Wi-Fi: it starts offline, retries every 30 seconds, and sets the clock once it connects.

## Wiring

| Part | Pin on the part | ESP32 GPIO |
|---|---|---|
| OLED SSD1306 (I2C, address 0x3C) | SDA / SCL | 21 / 22 |
| DHT11 | Data | 4 |
| HC-SR04 | Trig | 32 |
| HC-SR04 | Echo | 33, through a voltage divider |
| PIR sensor | OUT | 14 |
| Buzzer | + | 27 |
| Buttons: Up, Down, Select, Back, Start | Other side to GND | 18, 19, 23, 25, 26 |

The buttons use the ESP32's internal pull-ups, so they need no resistors.

> **Echo needs a divider.** A 5 V HC-SR04 sends 5 V on Echo, and ESP32 pins are rated for 3.3 V. Put 2.2 kΩ between Echo and GPIO 33, and three 1 kΩ in series (3 kΩ) between GPIO 33 and GND. That gives about 2.9 V.

## Run it

1. In the Arduino IDE, install the **esp32** boards package.
2. Install these libraries: **Adafruit SSD1306**, **Adafruit GFX** and **DHT sensor library** (by Adafruit).
3. In `desktop_with_Ultrasonic/`, copy `secrets.example.h` to `secrets.h` and enter your 2.4 GHz Wi-Fi name and password. Git ignores `secrets.h`.
4. Open `desktop_with_Ultrasonic.ino`, choose **ESP32 Dev Module** and upload.

## How the code works

- The timer, sensors, buzzer and screen updates are scheduled with `millis()` instead of long delays.
- Buttons act once per press by comparing each reading with the previous one. The 20 ms loop delay hides most contact bounce.
- The distance is smoothed: `0.65 x previous + 0.35 x new`.

## Known limits

- Connecting to Wi-Fi and syncing the time can hold up the start by up to about 20 seconds.
- `pulseIn()` blocks for up to 30 ms when the ultrasonic sensor hears no echo.

## Next steps

- Move sensing, display and Wi-Fi into separate FreeRTOS tasks
- Time the echo with an interrupt instead of `pulseIn()`
