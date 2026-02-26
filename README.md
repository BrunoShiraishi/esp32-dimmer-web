# 🔌 ESP32 Dimmer Web Simulator

## 📌 Description
This project simulates a dimmer system using a web interface.
A potentiometer (slider) controls LED brightness and activates a relay when a threshold is reached.

## 🏗 Architecture
- Backend: Flask (Python)
- Frontend: HTML + CSS + JavaScript

## ⚙ How It Works
1. User moves the slider (0-100)
2. JavaScript simulates PWM by adjusting LED brightness
3. If value >= 70%, relay is activated
4. Lamp turns on visually

## 🚀 How to Run

pip install -r requirements.txt  
python app.py  

Open in browser:  
http://localhost:5000

## 🎯 Concepts Applied
- Event-driven programming
- DOM manipulation
- Conditional logic
- Client-server architecture
- IoT simulation concept

## 👨‍💻 Author
Bruno Shiraishi