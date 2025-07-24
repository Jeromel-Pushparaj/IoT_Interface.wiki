## Getting Started

### Prerequisites

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/)
---

### Setup & Run

1. **Clone the repository:**
   ```sh
   git clone https://github.com/Jeromel-Pushparaj/IoT_Interface.git
   cd IoT_Interface
   ```
2. Setting up Environment Variables

    1. Copy the `.env.example` to `.env`:
    ```bash
      cd mqtt-subscriber
      cp .env.example .env
      
      cd ./../backend/config
      cp auth.example.php auth.php
    ```
2. **Start all services:**
   ```sh
   docker-compose up --build
   ```
   This will start:
   - PHP backend (on [http://localhost:8080](http://localhost:8080))
   - MongoDB (on port 27017)
   - Mongo Express (on [http://localhost:8081](http://localhost:8081))
   - MQTT Broker(RabitMq) (on port 1883, WebSocket on 9001)

3. **Access Mongo Express:**
   - URL: ://[http://localhost:8081](httplocalhost:8081)
   - Username: `admin`
   - Password: `admin123`
---

### Features
- **User Authentication** (JWT-based)
- **Device Registration & Management**
- **Device Ownership** (per-user)
- **Device Status Update via MQTT**
- **REST API** for user and device operations
- **MongoDB** for persistent storage
- **MQTT Broker** (RabitMq) for device communication
- **Mongo Express** for database management UI
- **Docker Compose** for easy setup







