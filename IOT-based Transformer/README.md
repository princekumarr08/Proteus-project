# Smart AI Transformer Protection System

**Prince Kumar | B.Tech Electrical Engineering | KIIT University**
For more connect on me  Discord: *tehet_rx*
or in insta:*prince.kr_08*

A low-cost transformer protection and monitoring system. It measures voltage and current, shows live readings, **automatically disconnects the load on overload**, cools the transformer with a fan, and sends **WhatsApp alerts**. You can also chat with the system on WhatsApp to check status.

---

## What it does

| Feature | How |
|---|---|
| Measure voltage and current | ZMPT101B voltage sensor + ACS712 current sensor |
| Show live readings | 16x2 LCD (V, I, temperature, load %) |
| Auto load cut | Relay trips when load reaches **85%** |
| Auto reconnect | Relay closes again when load drops below 85% |
| Overheat protection | DHT11 sensor, cooling fan turns ON above **35 °C** |
| Local alarm | Buzzer + GREEN (normal) / RED (overload) LEDs |
| Remote alert | ESP8266 sends a WhatsApp message on overload |
| WhatsApp bot | Send `hi` to get a menu: status, temperature, full report |

---

## How it works (simple)

```
220V AC -> Transformer (12V AC) -> Bridge rectifier (DC)
                                        |
        +-------------------------------+----------------+
        |                               |                |
   Voltage sensor                 Current sensor      DHT11 (temp)
        |                               |                |
        +----------> Arduino Nano <-----+----------------+
                          |
     +--------+-----------+-----------+---------+
     |        |           |           |         |
   LCD     Relay (load)  Fan relay  LEDs     Buzzer
                          |
                  Serial (TX/RX)
                          |
                       ESP8266 --WiFi--> Node.js server --> WhatsApp (UltraMsg)
```

1. The transformer steps 220V down to 12V AC. A bridge rectifier and capacitor turn it into DC.
2. The two sensors send readings to the Arduino Nano every 500 ms.
3. The Arduino calculates `Load % = (Current / Rated Current) x 100`.
4. If load is 85% or more, the Arduino trips the relay (load disconnected), turns the RED LED on, beeps, and sends `ALERT,load,current,voltage` to the ESP8266.
5. The ESP8266 sends the alert over WiFi. The server forwards it to WhatsApp.

---

## Hardware

| Part | Purpose |
|---|---|
| Arduino Nano | Main controller |
| ESP8266 NodeMCU | WiFi and alerts |
| 12V step-down transformer | Power source under test |
| Bridge rectifier + 1000 uF capacitor | AC to DC |
| ZMPT101B module | Voltage sensing |
| ACS712 5A module | Current sensing |
| 2x 5V relay modules | Load cut and fan control |
| DHT11 (+ 10k pull-up) | Temperature and humidity |
| 16x2 LCD | Display |
| LEDs (green, red), buzzer, small DC fan | Indicators and cooling |

### Arduino Nano pin map

| Pin | Connected to |
|---|---|
| A0 | Voltage sensor OUT |
| A1 | Current sensor OUT |
| A2 | LED (normal) |
| A3 | LED (overload) |
| A4 | Load relay IN |
| D2 | DHT11 data |
| D3 | Fan relay IN |
| D4 | Buzzer |
| D5, D6, D7, D8, D9, D10 | LCD RS, E, D4, D5, D6, D7 |
| TX (D1) | ESP8266 RX (use a voltage divider, ESP8266 is 3.3V) |
| RX (D0) | ESP8266 TX |

The relay is wired to **NC** (normally closed): the load stays connected until the Arduino switches the relay.

---

## Simulation (Proteus 8)

The full circuit was built and tested in Proteus first. Compile the Arduino code in Arduino IDE, export the compiled binary (`.hex`), then load it into the Arduino Nano component in Proteus. Turn the load potentiometer up to see the relay trip, LED change, and buzzer sound. Proteus cannot send real internet messages, so the WhatsApp part is tested on real hardware.

---

## Software setup

### 1. Arduino Nano
Open the Nano sketch in Arduino IDE, select **Arduino Nano**, and upload. Libraries needed: `DHT sensor library`, `LiquidCrystal`.

### 2. ESP8266
- In Arduino IDE, install the **ESP8266** board package and select **NodeMCU 1.0**.
- Set your WiFi name and password in the sketch.
- Upload.

### 3. WhatsApp service (UltraMsg)
1. Create an account at [ultramsg.com](https://ultramsg.com) and create an instance.
2. Scan the QR code from WhatsApp: **Settings > Linked Devices > Link a Device**.
3. Note your **Instance ID** and **Token**.
4. 
## Connect it to your mobile

1. Keep the laptop on with internet, with the server and ngrok running.
2. From **another phone**, send `hi` to the WhatsApp number linked in UltraMsg. (WhatsApp does not deliver a message you send to your own number, so test from a second phone or a friend.)
3. The bot replies with the menu:

| Reply | Action |
|---|---|
| `1` | Live voltage, current, load, temperature |
| `2` | Disconnect load |
| `3` | Reconnect load |
| `4` | Temperature and fan status |
| `5` | Full report |

Overload alerts arrive automatically on the same chat.

---

## Current status

- Done: simulation, sensing, relay trip, LCD, LEDs, buzzer, fan control, WhatsApp and Telegram alerts, WhatsApp menu bot.
- In progress: `Disconnect` and `Connect` from WhatsApp currently update the server status only. The next step is for the ESP8266 to poll the server for the command and drive the relay.

---

## Security

Never upload your tokens to GitHub.
- Keep secrets in `.env` and add `.env` to `.gitignore`.
- Do not hardcode WiFi passwords, UltraMsg tokens, or Telegram bot tokens in code you push.
- If a token was ever committed, regenerate it in UltraMsg / BotFather.

## Safety

This project works on the low-voltage (12V) side of the transformer. Be careful with the 220V mains side and ask a qualified person before connecting it.
