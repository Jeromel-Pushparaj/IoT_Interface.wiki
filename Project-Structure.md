# Project Structure:

```txt
IoT_Interface/ 
│ 
├── backend/ # PHP backend code and API 
|   │ 
|   ├── public/ # Entry points (e.g. index.php) 
│   ├── src/ # Controllers, models, middleware, etc. 
│   ├── config/ # Backend configuration files 
│   ├── APIDocumentation.md # API documentation 
│   └── ... # Other backend files 
│ 
├── frontend/ # React web client 
│   ├── public/ # Static assets (index.html, favicon, etc.) 
│   ├── src/ 
│   |   ├── components/ # Reusable React components (DeviceCard, Sidebar, etc.) 
|   |   ├── pages/ # Page components (Dashboard, WifiPage, etc.) 
│   |   ├── hooks/ # Custom React hooks 
│   |   ├── services/ # Frontend service modules (mqttService.js, api.js) 
│   |   └── ... # Other frontend source files 
│   ├── package.json # Frontend dependencies 
│   └── ... # Other frontend files 
│ 
├── mongo/ # MongoDB initialization scripts and data 
│   ├── init/ # Initialization scripts 
|   └── ... # Other MongoDB files 
│ 
├── mqtt-broker/ # RabitMq MQTT broker config and data 
│     └── ... # Other MQTT broker files 
|
├── mqtt-subscriber/ # Micro-Service responsible for storing a Mqtt messages going between device and front-end
│     ├── mqtt_subscriber.py # mqtt_subscriber is resonponsible for the storin things files 
│     └── ... # Other Micro Serverice files 
|     
|
├── rabbitmq/ #it's for rabbitmq docker volume
|
├── docker-compose.yml # Docker Compose orchestration file 
├── README.md # Project overview and setup instructions 
└── .env # Environment variables (if used)
```