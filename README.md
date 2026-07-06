# Distributed Vehicle Access System via NB-IoT and UDP Gateway

A secure, low-power, and data-optimized distributed IoT system designed for automated vehicle access control using dynamic QR codes. This project demonstrates an end-to-end communication chain, converting raw, minimal binary UDP packets sent over a cellular Narrowband IoT (NB-IoT) network into structured HTTPS REST API requests processed within a serverless cloud environment.

---

## 🏗️ System Architecture

The system is architected across multiple layers to decouple the low-power edge hardware from the central cloud backend using a custom asynchronous proxy gateway.

![System Schematic](assets/system_schematic.png)

### 1. Edge Layer (Hardware Nodes)
* **Sensing Node (ESP32-CAM):** Operates primarily in a niez-energy `Deep Sleep` state. Upon activation by a passive infrared (PIR) motion sensor, it fires a hardware interrupt, initializes the camera sensor, and decodes the dynamic QR code from a user's mobile display locally using the embedded `Quirc` library (Edge Computing). The extracted token is then passed via local Wi-Fi to the concentrator.
* **Cellular Transmit Node (Raspberry Pi 4 + SIM7080G):** Acts as a local Edge Gateway. It serializes the text token into a hyper-optimized binary stream with a dedicated `Security Byte` to minimize transmission airtime. It manages the cellular connection using AT commands, sending the payload as an connectionless UDP datagram over the mobile operator's private APN (`Data over NAS` mechanism).

### 2. Integration Layer (Asynchronous VPS Gateway)
* **Reverse Proxy Gateway (Debian 12 + Python 3 asyncio):** A secure, broad-band connected server acting as the single exposure point to the public internet. It asynchronously listens on a dedicated UDP port, verifies packet integrity and origin against a *Pre-Shared Key* (PSK), and drops unauthenticated traffic in under 1 ms. Upon validation, it transforms the raw binary data into a structured JSON object and forwards it as a secure HTTPS POST request to the cloud.

### 3. Cloud Layer (AWS Serverless Backend)
* **Amazon API Gateway:** Secures the entry point by enforcing enterprise `X-API-Key` validation.
* **AWS Lambda & Amazon DynamoDB:** A serverless function executes fully atomic ACID transactions (`transact_write_items`) to simultaneously check the Anti-Passback status of the user (`AuthorizedKeys` table) and safely increment/decrement the real-time capacity counter (`GarageCapacity` table).
* **Web Administration (SPA):** A responsive frontend hosted on `Amazon S3` and distributed globally via `Amazon CloudFront` (CDN) to visualize real-time garage occupancy.

---

## 📷 Hardware Prototyping

### Edge Sensing Node (ESP32-CAM & PIR AM312)
The terminal wakes up upon thermal detection, captures the framebuffer into the external PSRAM, and triggers visual status feedback via indicator LEDs based on the server response.

![ESP32-CAM Node](assets/esp32_cam_uploop.jpg)

### Edge Cellular Gateway (Raspberry Pi 4 & Waveshare SIM7080G HAT)
Handles serialization, AT command sequencing, and high-gain external antenna transmission over the NB-IoT network.

![Raspberry Pi Node](assets/raspberry_pi_hat.jpg)

### Cloud Administration Dashboard
A responsive Single Page Application (SPA) showcasing current occupancy status fetched asynchronously via the Fetch API from the cloud backend.

![Web Dashboard](assets/web_dashboard.png)

---

## 📊 Performance & Test Results

Empirical testing based on a sample size of **50 consecutive test cycles** yielded the following metrics:

* **System Reliability:** **98% success rate** (49/50 successful entry authorizations). The single packet loss within the UDP transport layer was gracefully handled by the edge application's built-in timeout, providing instant feedback to the user.
* **End-to-End Latency ($T_{total}$):**
  * **Warm State Lambda:** **2.1 to 2.8 seconds** (fully optimized flow under normal traffic).
  * **Cold Start Lambda:** **3.1 to 3.6 seconds** (initial container allocation after prolonged inactivity).

The resulting latencies successfully satisfied all user experience (UX) non-functional requirements without impacting the overall traffic flow at logistical entry gates.
