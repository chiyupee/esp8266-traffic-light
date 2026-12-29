# ESP8266 Web-Controlled Traffic Light🚦🚗

A traffic light that runs on an ESP8266. The board serves its own web page, and
clicking the lights on the page switches real LEDs while animated cars drive
across the screen whenever the light is green.

## Features
- Red, yellow and green LEDs controlled from a browser over WiFi
- Realistic light sequence (red → red+yellow → green → yellow → red)
- Blinking-yellow mode, handled on the ESP8266 itself
- Animated cars that only drive on green
- Web page (HTML, CSS, JS, images, video) served from the ESP8266's flash (SPIFFS)

## Hardware
- ESP8266 board
- 3 LEDs with resistors: red on GPIO 0, green on GPIO 2, yellow on GPIO 4
- The LEDs are switched **active-low** (`LOW` = on, `HIGH` = off)

## Setup
1. Install the ESP8266 board package and the SPIFFS upload tool in the Arduino IDE.
2. Open `traffic_light/traffic_light.ino` and put your WiFi details in these two lines:
   ```cpp
   #define STASSID "your-wifi-name"
   #define STAPSK  "your-wifi-password"
   ```
   Do not commit your real WiFi details.
3. Upload the sketch to the board.
4. Upload the `traffic_light/data/` folder to the board's flash with the SPIFFS upload tool.
5. Open the Serial Monitor at 115200 baud and note the IP address.
6. Open that IP address in a browser and click the lights.

## How it works
The browser sends simple requests to the board (`/redon`, `/redoff`,
`/greenon`, `/greenoff`, `/yellowon`, `/yellowoff`, `/yellowblink`), and the
ESP8266 switches the matching LED. `script.js` runs the light sequence and
the car animation (`setTimeout` for the steps, `setInterval` to loop the cars
while the light is green).

## Project structure
```
traffic_light/
├── traffic_light.ino   ESP8266 web server and LED control
└── data/               web page uploaded to SPIFFS
    ├── index.html
    ├── script.js
    ├── style.css
    ├── viss.mp4
    └── carr1.png, carr3.png, carr6.png, carr7.png
docs/
└── Daily-Task-7.pdf    slides from the milestone 5 and 6 presentation
```

## Known issues
- Minor LED glitches when switching lights quickly.
- The slides in `docs/` show the code as presented at the milestone. The CSS
  was adjusted afterwards, so the car positions differ slightly.

## Team
Built by Shalika Manoj, Hadassah Okogie and Tomoghna Mitra.