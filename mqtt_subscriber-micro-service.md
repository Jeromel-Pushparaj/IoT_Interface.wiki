# Device Data Listener Microservice

## Overview

This microservice, named `mqtt-subscriber`, is responsible for subscribing to MQTT topics and persisting incoming device messages into a MongoDB collection. It is a core part of the **IoT Interface** system and is fully containerized using Docker Compose, requiring no manual setup from contributors or deployers.

---

## Folder Structure

```
mqtt-subscriber/
│
├── .env               # Environment-specific variables (not committed)
├── .env.example       # Sample env file for contributors
├── Dockerfile         # Docker container definition for the microservice
└── mqtt_subscriber.py # Main entry point of the microservice
```

* **`.env`**: Actual environment configuration, should be kept secret and used locally or in deployment.
* **`.env.example`**: Template to help contributors set up their own `.env` file.
* **`Dockerfile`**: Defines how this service is built and run in a Docker container.
* **`mqtt_subscriber.py`**: Main Python script responsible for subscribing and processing MQTT messages.

> **Note**: This service is automatically started and configured via the root-level `docker-compose.yml`. No additional commands are required to start it.

> NOTE: Read [this-page](Getting-Started) for initial setuping.
---

## How It Works

1. Subscribes to MQTT topics matching the pattern `device/+/+`.
2. On receiving a message:

   * Extracts `device_id` from the topic.
   * Checks if a corresponding document exists in MongoDB.
   * Updates it if found, or inserts a new one with timestamps and raw data.
3. Stores all messages in the `device_data` collection in MongoDB.

---

## Architecture Diagram

<img width="1116" height="991" alt="image" src="https://github.com/user-attachments/assets/c8481958-1f12-449c-86ce-11c828bd4bf9" />


---


