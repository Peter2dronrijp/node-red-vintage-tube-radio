# node-red-vintage-tube-radio
A retro vintage tube internet radio built with Node-RED Dashboard 2.0, featuring an illuminated 88-106 MHz dial, rotary knobs, EM84 tuning indicator, live ICY metadata, and weather display.

# 📻 Node-RED Vintage Tube Radio (Dashboard 2.0)

A nostalgic, interactive vintage tube internet radio built in **Node-RED** using **Dashboard 2.0 (`@flowfuse/node-red-dashboard`)**. Designed for a 10-inch tablet (landscape) connected to a soundbar, running on a Raspberry Pi 4.

<img width="2496" height="988" alt="Tube_Radio" src="https://github.com/user-attachments/assets/ae2948de-e9c0-43a1-af48-bf51f5302a8a" />

## ✨ Features
- **Illuminated Glass Dial (88 – 106 MHz):** Displays your custom station list with a smoothly moving red tuning needle.
- **Interactive Bakelite Rotary Knobs:** Touch- and mouse-friendly rotary knobs for **Volume** and **Tuning (Dial)**.
- **EM84 Magic Eye Indicator:** Authentic green glowing tuning bar that closes when a station is `ON AIR`.
- **Live Stream Metadata:** Automatically reads the current artist and song title (`StreamTitle`) directly from the audio stream every 10 seconds.
- **Local Weather & Temperature:** Displays live weather conditions and temperature next to the power switch.
- **Power Toggle Switch:** Realistic power switch that stops audio and smoothly dims the dial illumination, knobs, and displays.

## 🛠️ Requirements
1. **Node-RED** (v3 or v4)
2. **Dashboard 2.0:** Install `@flowfuse/node-red-dashboard` via *Manage Palette*.
3. **`curl` & `head`:** Pre-installed on Raspberry Pi OS (used by the `exec` node to fetch live ICY stream metadata).

## 🚀 Installation
1. **Create your station list:**
zenders.json [zenders.json](https://github.com/user-attachments/files/36840619/zenders.json)
2. Import the Flow:
	• Download flow.json from this repository.
	• In Node-RED, go to Menu > Import and paste the contents of flow.json.
	• Open the Lees zenders.json (file in) node and update the file path to match your username (e.g. /home/pi/zenders.json).
3. Customize Weather (Optional):
	• By default, the weather node fetches live Dutch KNMI weather data via Buienradar.
	• International users can replace the URL in the Zet weer URL node with Open-Meteo using their own latitude and longitude.
4. Deploy & Enjoy:
	• Click Deploy and open http://<your-pi-ip>:1880/dashboard/radio in your browser (or fullscreen using Hermit on Android).

🇳🇱 Dit project is ontwikkeld en getest op een Raspberry Pi 4 en een Samsung Galaxy Tab S6 (10.5"). Veel luisterplezier!
