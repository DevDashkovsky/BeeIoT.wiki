# 0. Authors
* [Statsenko Ilya](https://github.com/tipo-tawerka)
* [Dashkovsky Egor](https://github.com/DevDashkovsky)
* [Fedotkin Nikita](https://github.com/Avtobot22)
* [Masolygin Maksim](https://github.com/KrutoiArbuz)

---

# 1. Goals and Limitations

## 1.1. Key functional requirements
The system is designed for remote monitoring of apiaries and assisting beekeepers in hive management.
* **Telemetry collection:** The system must collect data (temperature, noise level) from sensors inside the hive at a configurable interval. Hive weight is entered manually by the beekeeper through the mobile application.
* **Notification system:** When indicators exceed critical thresholds - temperature outside the 29-39 °C range typical for the brood area, day-to-day mean noise level change exceeding 200 Gz, low battery, weak cellular signal or device-reported errors - the user must receive a push notification delivered via Firebase Cloud Messaging.
* **Device management:** The user must be able to register a sensor hub by its identifier (manually or by scanning a QR code) and link the registered hub to a virtual hive within the mobile application.
* **Queen Bee Calendar:** The system must automatically calculate the queen bee's development stages (egg -> larva -> capping -> emergence -> maturation -> mating flight -> oviposition) based on a single starting date entered by the user.
* **Chronological analysis:** Visualization of temperature, noise and weight readings as charts for an arbitrary period selected by the user.
* **Hive lifecycle:** The user must be able to archive a hive that is no longer in use, restore it from the archive, or permanently delete it together with all linked data.
* **Hive work log:** The user must be able to record beekeeping operations performed in each hive (create, edit, delete work entries).
* **Content administration:** A separate role of content administrator must be able to manage the "How to use" instructions and the "About" texts displayed in the mobile application through a dedicated web panel.

## 1.2. Non-functional requirements
* **Energy efficiency (IoT):** Sensor nodes must operate on battery power (a single 18650 Li-Ion cell) for extended periods (months) by relying on the deep-sleep modes of the ESP32-S3 between measurement cycles.
* **Network fault tolerance (Connectivity):** Sensor nodes must accumulate telemetry locally (in RAM, on an SD card or in internal flash, depending on configuration) during cellular network outages and replay it once the connection is restored. The server side must guarantee idempotent ingest of replayed messages.
* **Low Latency:** Data transmission from the sensor to the server must be optimized for narrow-band cellular conditions (NB-IoT). The MQTT protocol is used to minimise overhead on the radio link.
* **Security:** User data must be isolated per account. Interaction with the REST API must be protected by JWT bearer authentication; user passwords must be stored as bcrypt hashes only.

## 1.3. Architectural goals
* Support for the **MQTT protocol** must be ensured to minimise traffic and sensor power consumption.
* The server architecture must follow the principles of **Clean Architecture**, strictly separating business logic from the transport and infrastructure layers.
* System deployment must be carried out via containerisation (**Docker**) to simplify migration between servers. **Docker Compose** must be used for orchestration of all server-side services.
* Server-side ingestion must be idempotent so that retried publishes from the device (after temporary loss of connection) do not produce duplicated readings.

## 1.4. Additional goals, restrictions, and preferences
* **Server language:** Go (Golang) - chosen for high performance, strong typing and native concurrency support.
* **Mobile platform:** Android 8.0+ (API 26, targetSdk 36) (Kotlin, Jetpack Compose, Material Design 3) - chosen for native Android development capabilities and broad device coverage.
* **Web administration panel:** React 19 + TypeScript (Vite, Material UI) - used by content administrators to manage instructions and About-screen texts; not exposed to end users.
* **Microcontrollers:** ESP32-S3 with MicroPython firmware to accelerate development.
* **Cellular modem:** SIM7020C providing NB-IoT (LTE Cat-NB1) connectivity with a built-in MQTT client driven by AT-commands (AT+CMQ*).
* **Sensors:** DS18B20 (temperature, 1-Wire) and INMP441 (acoustic noise, MEMS I²S microphone).
* **Database:** PostgreSQL 16 as primary storage; Redis 7 for JWT whitelists, email confirmation codes, sensor cache and notification queues.
* **Message broker:** Eclipse Mosquitto - chosen for its lightweight nature and native MQTT support.
* **Push notifications:** Firebase Cloud Messaging (FCM) as the delivery channel to end-user devices.

---

# 2. Goals Analysis

## 2.1. Data Transmission Protocol (IoT -> Server)
To meet the energy-efficiency requirements and to provide robust operation over narrow-band NB-IoT links, an analysis of transport protocols was conducted.

* **Option A: HTTP/REST**
  * *Pros:* Simplicity of implementation, native support everywhere.
  * *Cons:* High overhead (textual headers), need to establish a TCP connection for every request, lack of Quality-of-Service guarantees. Unsuitable for battery-powered devices on narrow-band cellular links.
* **Option B: MQTT**
  * *Pros:* Lightweight binary protocol, Quality-of-Service support, small packet size (from 2 bytes), publish/subscribe capability, retained messages allowing the server to deliver device configuration even while the device is offline.
  * *Cons:* Requires a separate message broker.

> **Decision: MQTT 3.1.1 is selected.**
> This allows the ESP32-S3 to wake up, exchange messages within seconds and return to deep sleep. All telemetry, status and configuration messages are exchanged with QoS 1 (at-least-once delivery). Server-side idempotency is guaranteed by a UNIQUE(hub_id, recorded_at) constraint on the telemetry tables together with INSERT ... ON CONFLICT DO NOTHING. Using QoS 1 with server-side idempotency is more energy-efficient than QoS 2 because it requires one fewer network round-trip per message.

## 2.2. Data Storage
It is necessary to store both relational data (users, hives, queens, sensor hubs, work entries) and time-series data (sensor readings).

* **Option A: NoSQL (MongoDB / InfluxDB)**
  * *Pros:* Good for telemetry workloads.
  * *Cons:* Complicates the management of relations (User -> Hive -> Sensor) and ACID transactions; weak schema enforcement.
* **Option B: Relational DBMS (SQL)**
  * *Pros:* Ensures data integrity and strict relations, mature ecosystem, well-known operational practices.

> **Decision: PostgreSQL 16 is selected as the primary storage.**
> Redis 7 is used to store "hot" data: the JWT token whitelist, short-lived email confirmation codes, cached latest sensor readings and device status, as well as notification queues - to reduce the I/O load on PostgreSQL and to support fast, atomic LPUSH/LRANGE/DELETE operations on per-user notification lists.

## 2.3. Authentication and Security
Considering the presence of a mobile client, a web administration panel and a public REST API, a token-based scheme is required.

> **Decision: Token-based authentication (JWT).**
* **Algorithm:** HMAC-SHA256 (HS256).
* **Token lifetime:** 30 days.
* **Token revocation:** A whitelist stored in Redis is used. A token is considered valid only if it is present in the per-user set in Redis; logging out or deleting the account removes the token from the set and immediately invalidates it.
* **Passwords:** User passwords are stored in PostgreSQL exclusively as bcrypt hashes with default parameters.
* **Two-factor confirmation for sensitive operations:** Registration and password change require a six-digit code delivered to the user's email through an external SMTP server; the code (together with the new password hash) is stored in Redis with a TTL of five minutes and is invalidated upon use.

---

# 3. Solution Description

## 3.1. Modules and subsystems
The system consists of four major subsystems.

### 1. IoT Edge (Sensor Node)
* **Responsibility:** Collection of physical metrics inside the hive (temperature, acoustic noise) and reliable delivery of measurements to the server.
* **Stack:** ESP32-S3, MicroPython.
* **Libraries:** Custom drivers for SIM7020C and an alternative Wi-Fi transport, umqtt.simple, ds18x20, machine (deep sleep), framebuf/os for local buffering on SD or internal flash.

### 2. Backend Service (Server)
* **Responsibility:** Business logic, REST API, MQTT message processing, persistence, scheduled analyzers, notification dispatch.
* **Stack:** Go.
* **Architecture:** Clean Architecture (domain / usecase / infrastructure / transport layers).
* **Key components:**
  * *HTTP Router:* go-chi/chi v5 with Logger, Recoverer, Timeout (5 s), CORS, CheckAuth and CheckAdmin middlewares.
  * *MQTT Client:* paho.mqtt.golang, subscribing to /device/+/data and /device/+/status.
  * *PostgreSQL driver:* jackc/pgx (pgxpool, min = 10, max = 30 connections).
  * *Redis client:* go-redis.
  * *Push notifications:* Firebase Admin SDK (FCM).
  * *Email:* SMTP client for confirmation codes.
  * *Background analyzers:* Scheduled goroutines for temperature and noise anomaly detection (period = 24 h).

### 3. Mobile Client (Android)
* **Responsibility:** Primary user interface for beekeepers - hive management, telemetry visualisation, queen calendar, work log, notifications, account management.
* **Stack:** Kotlin, Jetpack Compose, Material Design 3.
* **Architecture:** MVVM with a layered data/domain/presentation split.
* **DI:** Koin.
* **Networking:** Retrofit + OkHttp with Kotlinx Serialization, request authentication via JWT interceptor.
* **Persistence:** DataStore for preferences and JWT (no local relational cache - telemetry history is always fetched from the server).
* **Charts:** Vico.
* **QR scanning:** Google ML Kit Code Scanner for adding sensor hubs.

### 4. Web Administration Panel
* **Responsibility:** Management of editorial content (instructions, About texts) displayed inside the mobile application. The panel is not used for hive or user management.
* **Stack:** React 19, TypeScript, Vite, Material UI, Zustand (auth store with persistence to localStorage), React Query, Axios.
* **Access:** Restricted to users whose account has the is_admin flag set.

## 3.2. Deployment
Server-side deployment is performed on a single Linux VPS using Docker Compose. The following containers compose the system:
* **nginx** - public reverse proxy with TLS termination and rate limiting (ports 80/443).
* **go-server** - main backend application; not exposed publicly.
* **postgres:16** - relational database (port 5432, internal network only); schema is initialised through init.sql.
* **redis:7-alpine** - in-memory store (port 6379, password-protected, internal network only).
* **mosquitto** - MQTT broker (port 1883, exposed for sensor nodes).
* **swagger-ui** - interactive API documentation, served only inside the internal network.
* **web-admin** - built React panel served by an internal nginx container.

All services join a single Docker network (app-net); only nginx and mosquitto publish ports externally. Sensor nodes connect directly to the MQTT broker; mobile and web clients connect through the public reverse proxy.

---

# 4. Key Architectural Elements

## 4.1. Telemetry and MQTT Protocol
Data exchange is initiated by the sensor node. The structure of MQTT topics and payloads is strictly defined.

### 1. /device/{device_id}/data - sensor -> server, QoS 1
{
  "temperature": 34.5,
  "temperature_time": 1708099200,
  "noise": 45.3,
  "noise_time": 1708099200,
  "weight": -1,
  "weight_time": 0
}
* **temperature** (float) - temperature in °C; -1 if the sensor failed to read.
* **temperature_time** (int64) - Unix timestamp of the temperature measurement.
* **noise** (float) - noise level in dB SPL; -1 if the microphone failed to produce a valid sample.
* **noise_time** (int64) - Unix timestamp of the noise measurement.
* **weight** (float) - always -1 in the current firmware (load cell is out of scope); manual values are entered from the mobile app and persisted server-side.
* **weight_time** (int64) - always 0 in the current firmware.

### 2. /device/{device_id}/status - sensor -> server, QoS 1
{
  "battery_level": 85,
  "signal_strength": 75,
  "timestamp": 1708099200,
  "errors": []
}
* **battery_level** (int) - 0-100 % battery state of charge; -1 if battery monitoring is unavailable.
* **signal_strength** (int) - 0-100 % NB-IoT signal strength derived from CSQ; -1 if no signal.
* **timestamp** (int64) - Unix timestamp of the status message.
* **errors** ([]string) - array of error tags reported by the firmware; empty if everything is OK.

### 3. /device/{device_id}/config - server -> sensor, QoS 1, retained
{
  "sampling_rate_noise": 60,
  "sampling_rate_temperature": 300,
  "restart_device": false,
  "health_check": true,
  "frequency_status": 600,
  "delete_device": false
}
* **sampling_rate_noise**, **sampling_rate_temperature** - measurement intervals in seconds; -1 keeps the current value.
* **frequency_status** - interval of status publications in seconds; -1 keeps the current value.
* **restart_device** - request a software reset of the device.
* **health_check** - request an immediate status publication.
* **delete_device** - disable the device, clear its local buffer and put it into an indefinite sleep.

### Server-side handling of incoming telemetry:
1. The MQTT handler receives a message and parses device_id from the topic.
2. The handler resolves the hive linked to the hub (fallback to a direct hub lookup if no hive is linked).
3. Cached latest readings in Redis are updated.
4. New rows are inserted into the temperature, noise and weight tables; duplicates are silently ignored thanks to UNIQUE(hub_id, recorded_at) + ON CONFLICT DO NOTHING.
5. The status handler checks battery_level, signal_strength and errors; if any of them crosses the alerting thresholds, a push notification is generated and delivered through FCM.

## 4.2. Module APIs (REST contract)
A standardised response envelope is used for all REST endpoints, which guarantees data-shape consistency on the client side.
{
  "status": "ok",
  "data": { ... },
  "error": null
}
For failed requests, status is set to "error", data is null and error contains a textual description.

### Key endpoint groups:
* POST /api/auth/login - issues a JWT.
* GET /api/hive/list - returns the list of the authenticated user's hives (requires Authorization header).
* POST /api/calcQueen/calc - invokes the queen development calendar.
* POST /api/telemetry/weight/set - stores a manually entered weight reading.
* GET /api/instructions/list - returns the published instructions for the "How to use" screen.

## 4.3. Queen Bee Calendar Algorithm
Implemented as a stateless service in the domain/calcQueen module.
* **Input:** start_date (the date a graft is placed).
* **Output:** The list of dates for each subsequent development stage of the queen bee - egg phases (vertical / inclined / lying), larval days, capping, pupation, emergence, maturation, mating flights and the first inspection of the laid eggs.

## 4.4. Registration and Confirmation Mechanism
A two-step process is used for verification of email-bound operations (registration, password change).
1. The user submits the email and password (or only the email, for a password reset).
2. The server generates a six-digit code and, where applicable, the bcrypt hash of the new password. Both are stored in Redis under a key tied to the email with a TTL of five minutes.
3. The user submits the code received by email.
4. On successful match the server writes the new user (or the new password hash) to PostgreSQL and issues a JWT, which is also stored in the per-user whitelist in Redis.

## 4.5. Local buffering on the sensor node
To satisfy the network fault tolerance requirement, the firmware implements a ring buffer for telemetry and status messages that cannot be transmitted immediately. The backend of the buffer is selected at configuration time among RAM, an SD card mounted over SPI2, or the internal MicroPython flash filesystem. 

Messages are flushed in batches when MQTT connectivity is available; upon receipt of QoS 1 acknowledgements they are removed from the buffer. After a successful NTP-based time synchronisation, the firmware re-evaluates the timestamps of buffered records to compensate for RTC drift accumulated during the offline period.

---

# 5. Platform

## 5.1. Hardware
* **Server:** Cloud VPS, x86-64 architecture, minimum 2 vCPU, 4 GB RAM, 40 GB disk.
* **Sensor node:** ESP32-S3 microcontroller; DS18B20 1-Wire temperature sensor; INMP441 MEMS I²S microphone; SIM7020C NB-IoT cellular modem; TP4056 + DW01 lithium-ion charger/protector; step-up 3 -> 5 V DC-DC converter; 18650 Li-Ion battery; SPST rocker switch; optional SD card for local buffering.

## 5.2. Software and Libraries

### Backend (Go):
* **Router:** go-chi/chi v5.
* **Database driver:** jackc/pgx with pgxpool.
* **MQTT client:** paho.mqtt.golang.
* **Redis client:** go-redis.
* **Push notifications:** Firebase Admin SDK (FCM).
* **Email delivery:** Standard library net/smtp.
* **Configuration:** Environment variables, parsed at startup.

### Mobile (Android):
* **Language:** Kotlin (compileSdk 36, minSdk 26, targetSdk 36).
* **UI:** Jetpack Compose, Material Design 3.
* **Networking:** Retrofit + OkHttp + Kotlinx Serialization.
* **Dependency injection:** Koin.
* **Persistence:** AndroidX DataStore (preferences and JWT).
* **Charts:** Vico.
* **QR scanning:** Google ML Kit Code Scanner.
* **Background work:** WorkManager.

### Web administration panel (React):
* **Language:** TypeScript.
* **Build tool:** Vite.
* **UI:** Material UI.
* **State management:** Zustand (with localStorage persistence for the auth store).
* **Data fetching:** React Query + Axios.

### Databases and broker (Docker images):
* **postgres:16** - primary relational database.
* **redis:7-alpine** - in-memory store.
* **eclipse-mosquitto** - MQTT broker.