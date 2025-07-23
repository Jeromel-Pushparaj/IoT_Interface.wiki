# 🚀 Getting Started

Follow these steps to set up and run the IoT Interface locally.

## ✅ Prerequisites
- Node.js (v18+)
- PHP (v8.0+)
- MongoDB
- Mosquitto MQTT Broker
- Python (for Raspberry Pi Pico firmware)
- Git

## 🛠 Installation

### 1️⃣ Clone the repo
```bash
git clone https://github.com/your-username/iot-interface.git
cd iot-interface
```

2️⃣ Backend setup (PHP)
Go to /backend

Configure your .env file:

```.env
MONGO_URI=mongodb://localhost:27017
MQTT_BROKER=192.168.1.12
SECRET_KEY=your_secret_key
```

Start PHP server:

```bash
php -S 0.0.0.0:8080 -t public
```

3️⃣ Frontend setup (React)

```bash
cd frontend
npm install
npm run dev
```

MQTT Broker
Start Mosquitto:
```bash
mosquitto -v
```
Flash Pico W Firmware
Use Thonny to flash pico/main.py.

📡 Connecting Your First Device
1. Scan QR to share WiFi
2. Device registers to backend
3. Control via dashboard


