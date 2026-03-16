# 0. Authors
* [Statsenko Ilya](https://github.com/tipo-tawerka)
* [Dashkovsky Egor](https://github.com/DevDashkovsky)
* [Fedotkin Nikita](https://github.com/Avtobot22)
* [Masolygin Maksim](https://github.com/KrutoiArbuz)

---

# 1. Goals and Limitations

## 1.1. Key functional requirements
The system is designed for remote monitoring of apiaries and assisting beekeepers in hive management.
* **Telemetry collection:** The system must collect data (temperature, noise level) from sensors inside the hive at a specified interval.
* **Notification system:** When indicators exceed critical thresholds (e.g., sudden freezing or theft/swarming detection via weight/noise), the user must receive a Push notification.
* **Device management:** The user must be able to link sensors (by ID) to virtual hives within the application.
* **Queen Bee Calendar:** The system must automatically calculate the queen bee's development stages (egg -> larva -> capping -> emergence -> maturation -> mating flight -> oviposition) and create task reminders for the beekeeper.
* **Chronological analysis:** Visualization of data in the form of charts for an arbitrary period.

## 1.2. Non-functional requirements
* **Energy efficiency (IoT):** Sensor nodes must operate on battery power (18650 Li-Ion) for extended periods (months) utilizing Deep Sleep modes.
* **Network fault tolerance (Connectivity):** Sensors must be able to accumulate data locally during GSM network outages. The mobile app must support an Offline-first approach.
* **Low Latency:** Data transmission from the sensor to the server must be optimized for poor connection conditions (2G/GPRS).
* **Security:** User data must be isolated. Interaction with the API must be protected via JWT.

## 1.3. Architectural goals
* Support for the **MQTT protocol** must be ensured to minimize traffic and sensor power consumption.
* The server architecture must be modular (**Clean Architecture**), strictly separating business logic from the transport layer.
* System deployment must be carried out via containerization (**Docker**) to simplify migration between servers. **Docker-compose** must be used for orchestration.

## 1.4. Additional goals, restrictions, and preferences
* **Server language:** Go (Golang) — chosen for high performance, strong typing, and native concurrency support.
* **Mobile platform:** Android 14+ (Kotlin, Jetpack Compose) — chosen for native Android development capabilities.
* **Microcontrollers:** ESP32-S3 using MicroPython to accelerate firmware development.
* **Database:** PostgreSQL as the primary storage; Redis for caching and queues.
* **Message Broker:** Eclipse Mosquitto — chosen for its lightweight nature and native MQTT support.

---

# 2. Goals Analysis

## 2.1. Data Transmission Protocol (IoT — Server)
To meet energy efficiency requirements and operation in 2G networks, an analysis of protocols was conducted.

* **Option A: HTTP/REST**
  * *Pros:* Simplicity of implementation, native support everywhere.
  * *Cons:* High overhead (Headers), need to establish a TCP connection for every request, lack of QoS. Unsuitable for battery power.
* **Option B: MQTT**
  * *Pros:* Lightweight binary protocol, Quality of Service (QoS) support, small packet size (from 2 bytes), publish/subscribe capability.
  * *Cons:* Requires a separate message broker.

> **Decision: MQTT is selected.** > This allows the ESP32-S3 to wake up, send data in seconds, and return to sleep. Using QoS 1 guarantees delivery (At least once).

## 2.2. Data Storage
It is necessary to store relational data (users, hives) and time-series data (sensor readings).

* **Option A: NoSQL (MongoDB/InfluxDB)**
  * *Pros:* Good for telemetry.
  * *Cons:* Complicates the management of relations (User -> Hive -> Sensor) and transactions.
* **Option B: Relational DBMS (SQL)**
  * *Pros:* Ensures data integrity and strict relations.

> **Decision: PostgreSQL is selected as the primary storage.** > Redis is used to store "hot" data: the JWT token whitelist, notification queues, and current device status (online/offline) to reduce the I/O load on PostgreSQL.

## 2.3. Authentication and Security
Considering the presence of a mobile client and REST API.

> **Decision: Token-based authentication (JWT).**
* **Algorithm:** HMAC-SHA256 (HS256).
* **Mechanism:** JSON Web Token (JWT) is used.
* **Token Revocation:** A WhiteList in Redis is used for Logout capabilities. A token is valid only if it exists in Redis.
* **Passwords:** User passwords are stored in PostgreSQL only as hashes (bcrypt).