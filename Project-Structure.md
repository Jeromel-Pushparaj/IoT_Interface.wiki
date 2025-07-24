
# IoT Interface Platform - Folder StructureBelow is a clear overview of the main folders and files in this project:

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
├── mqtt-broker/ # Mosquitto MQTT broker config and data 
|     ├── mosquitto.conf # MQTT broker configuration 
│     └── ... # Other MQTT broker files 
│ 
├── docker-compose.yml # Docker Compose orchestration file 
├── README.md # Project overview and setup instructions 
└── .env # Environment variables (if used)
```