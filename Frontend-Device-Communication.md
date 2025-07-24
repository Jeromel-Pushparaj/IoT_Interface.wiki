# Frontend-Device Communication Documentation

## Overview

The frontend of IoT_Interface enables users to interact with IoT devices via:

- **REST API** (for device management, status, and properties)
- **MQTT** (for real-time device control and data)
- **Bluetooth Low Energy (BLE)** (for device provisioning via QR code)

---

## 1. REST API Communication

### Device Management

- **Listing Devices:**  
  The frontend fetches the device list using:
  ```js
  api.get('/api/device/list')
  ```
  See `api` and usage in `DevicePage`, `ControlPage`, and `IoTDashboard`.

- **Device Status Update:**  
  Device status is updated via:
  ```js
  api.post('/api/device/update', { device_id, status })
  ```
  See `DeviceStatus`.

- **Device Details:**  
  Fetches device details:
  ```js
  api.get(`/api/device/show/${id}`)
  ```

- **Device Registration/Deletion:**  
  Devices can be registered or deleted via respective API endpoints.

### Authentication

- JWT tokens are stored in `localStorage` and attached to requests via `api`.
- Unauthorized requests redirect to `/login`.

---

## 2. MQTT Communication

- **Real-Time Control & Data:**  
  The frontend uses MQTT for instant device control and telemetry.
  - Example: Toggling a device:
    ```js
    mqttService.publish(`device/${deviceId}/toggle`, 'on' | 'off')
    ```
    See `Toggle`.

  - Example: Sending brightness:
    ```js
    mqttService.publish(`device/${deviceId}/brightness`, value)
    ```
    See `BrightnessSlider`.

  - **Live Data Subscription:**  
    ```js
    useMqttSubscription(`device/${deviceId}/livedata`, callback)
    ```
    See `LiveData`.

  - **Device Status Subscription:**  
    ```js
    useMqttSubscription(`device/${deviceId}/status`, callback)
    ```
    See `DeviceStatus`.

---

## 3. BLE (Bluetooth Low Energy) Communication

- **Provisioning via QR Code:**  
  The frontend uses `BleQrConnect` to scan a QR code containing BLE service info, connect to the device, and send WiFi credentials.

  - **Scan QR:**  
    Uses `html5-qrcode` to scan and parse device info.
  - **Connect BLE:**  
    Uses Web Bluetooth API to connect using scanned service/characteristic UUIDs.
  - **Send Credentials:**  
    Sends WiFi SSID and password to the device via BLE characteristic.

---

## 4. UI Integration

- **Device Cards:**  
  `DeviceCard` renders device controls (toggle, slider, live data, etc.) based on device properties.

- **Dashboard:**  
  `IoTDashboard` displays device status, statistics, and management table.

- **Navigation:**  
  `AppHeader` and `Sidebar` provide navigation between dashboard, devices, and control pages.

---

## 5. Example Flow

1. **User logs in** → JWT stored in localStorage.
2. **Dashboard loads** → Devices fetched via REST API.
3. **Device status shown** → Real-time updates via MQTT.
4. **User toggles device** → MQTT message sent.
5. **Device status change** → API call updates backend DB.
6. **Provision new device** → Scan QR, connect BLE, send WiFi credentials.

---

## References

- api.js
- DeviceCard.jsx
- DeviceStatus.jsx
- Toggle.jsx
- BrightnessSlider.jsx
- LiveData.jsx
- BleQrConnect.jsx
- iot-dashboard.jsx
- page.jsx
- page.jsx

---

For further details, see the [project wiki](https://github.com/Jeromel-Pushparaj/IoT_Interface/wiki).