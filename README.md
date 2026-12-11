# NB-IoT / UDP Gateway for a REST API

Bachelor's thesis prototype demonstrating a communication gateway between an NB-IoT/UDP device and a REST API. A QR-based vehicle access-control system serves as the integration scenario.

The main purpose is **message conversion, transport and reliable processing of authorization requests** across a distributed IoT architecture. This is a functional prototype, not a production-ready parking barrier controller.

## Architecture

![Original system overview](assets/process_flow.png)

```text
PIR sensors + ESP32-CAM (QR reader)
           |
           | Wi-Fi / TCP: newline-delimited JSON
           v
Raspberry Pi + SIM7080G modem
           |
           | NB-IoT / UDP: custom binary request
           v
Python asyncio gateway on VPS
           |
           | HTTPS / JSON
           v
Amazon API Gateway -> AWS Lambda -> Amazon DynamoDB
           |
           +-> Authorization result (reverse path)
           +-> Public capacity API -> S3/CloudFront monitoring page
```

The diagram above is an original project illustration. The text architecture and details below describe the **implemented** version.

### Components

| Component | Responsibility | Source |
| --- | --- | --- |
| ESP32-CAM | Detects motion on two PIR sensors, scans a QR code, sends an IN/OUT authorization request, displays the result using LEDs. | [ESP32-CAM firmware](https://github.com/chodec/bachelor-nbiot-esp32-cam) |
| Raspberry Pi / SIM7080G | Accepts a single TCP/JSON request, constructs a binary message, operates the cellular modem with AT commands, handles retries and returns the status. | [Raspberry Pi node](https://github.com/chodec/bachelor-nbiot-rpi-node) |
| VPS / UDP gateway | Validates the binary message, deduplicates requests, forwards them via HTTPS to AWS and encodes the binary response. | [VPS gateway](https://github.com/chodec/bachelor-nbiot-vps-gateway) |
| AWS backend | Provides authorization, anti-passback, capacity updates, employee administration and public occupancy information. | [AWS application](https://github.com/chodec/bachelor-nbiot-aws-app) |
| S3 / CloudFront frontend | Displays current garage occupancy. No graphical employee administration is implemented. | [Frontend source](https://github.com/chodec/bachelor-nbiot-aws-app/blob/main/fe/index.html) |

## Hardware

**Sensing terminal:** ESP32-CAM (AI Thinker), two AM312 PIR sensors (entry and exit) and red/green status LEDs. The PIR sensors initiate a QR scan; they do not prove that a vehicle physically crossed the entrance.

![ESP32-CAM prototype](assets/esp32_cam.jpeg)

**Cellular edge node:** Raspberry Pi with a Waveshare SIM7080G modem/HAT, connecting to the mobile NB-IoT network and sending UDP datagrams to the VPS.

![Raspberry Pi and modem](assets/raspberry_waveshare.jpeg)

## Message flow

1. A PIR sensor selects the requested direction (**IN** or **OUT**). The ESP32-CAM scans a QR code and sends a newline-terminated JSON message to the Raspberry Pi over local TCP.
2. The Raspberry Pi creates a request identifier (UUIDv4) and encodes a binary UDP packet, then transmits it through the SIM7080G modem over NB-IoT.
3. The VPS checks the packet type, device identifier, shared token, length and encoding, then converts the request into HTTPS/JSON for AWS.
4. AWS Lambda applies authorization, anti-passback and capacity rules using DynamoDB transactional writes.
5. The decision returns over the same chain, ending in **GRANTED**, **DENIED** or **ERROR** on the edge device.

### Binary protocol (current version)

**Request:** `[message_type:1][device_id:2][shared_token:2][request_id:16][qr_length:1][qr_utf8:N]`

- `message_type`: `0x11` (IN) or `0x12` (OUT)
- `request_id`: UUIDv4, sent as 16 raw bytes
- `qr_length`: unsigned 8-bit payload length (1–255 bytes)
- Multibyte integer fields use big-endian order.
- Total request size: **22 + N bytes** (54 bytes for a 32-byte QR identifier).

**Response:** `[0x03:1][status:1][request_id:16]` (18 bytes)

- `0x00`: denied
- `0x01`: granted
- `0x02`: technical error

The VPS also accepts the original protocol (`0x01` / `0x02`) for backward compatibility. The original packets do not carry a request ID and do not receive the new deduplication guarantees.

### Lost responses and duplicate requests

UDP does not guarantee delivery. The Raspberry Pi can resend a request **with the same UUID** when no definitive reply arrives. The VPS caches successful/denied decisions for up to 120 seconds and coalesces in-flight duplicates. The AWS backend additionally uses DynamoDB transaction client request tokens to limit duplicate state changes. These protections are time-bounded; they do not make delivery guaranteed.

## REST API

The AWS application exposes seven method/path combinations under `/qr-authorization-service`:

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/qr-authorization-service` | Read occupancy and free capacity |
| POST | `/qr-authorization-service` | Authorize IN/OUT |
| GET | `/qr-authorization-service/admin/employees` | List employees |
| POST | `/qr-authorization-service/admin/employees` | Create an employee |
| GET | `/qr-authorization-service/admin/employees/{qr_id}` | Get employee details |
| PATCH | `/qr-authorization-service/admin/employees/{qr_id}` | Update name or active status |
| DELETE | `/qr-authorization-service/admin/employees/{qr_id}` | Deactivate access (soft delete) |

A denied authorization is an application decision (HTTP 200 with `access: false`), not necessarily a transport error. API Gateway access restrictions and authorization settings are configured separately from the Lambda source; the presence of API-key headers in application code is not by itself proof of a complete security policy.

## Running the Python components

These commands are intended for the respective **already configured devices**, not to emulate the NB-IoT network on a desktop.

### Raspberry Pi

```bash
python3 -m pip install pyserial python-dotenv
python3 rpi_edge_node.py
```

Place the following **local-only** values in a non-committed `.env` file next to `authorization.py`:

```dotenv
VPS_IP=<your-vps-address>
VPS_PORT=5000
NB_IOT_APN=<operator-apn>
SECRET_TOKEN=<shared-integer-token>
```

The modem is accessed through `/dev/serial0`; available serial ports and cellular network registration depend on the Raspberry Pi/modem setup.

### VPS

```bash
python3 -m pip install aiohttp python-dotenv
python3 gateway.py
```

Configure `.env` on the VPS (do not commit it):

```dotenv
LISTEN_IP=0.0.0.0
LISTEN_PORT=5000
AWS_ENDPOINT=<https-api-endpoint>
AWS_API_KEY=<api-key>
SECRET_TOKEN=<same-shared-integer-token>
```

The shared token must be explicitly configured on both the VPS and Raspberry Pi. **It is a short shared field, not encryption or cryptographic message authentication.** Use network and cloud-side access controls appropriate for the deployment. Never commit real tokens, API keys, Wi-Fi credentials or personal QR identifiers.

### AWS

The backend in `aws-app/be/backend.py` is deployed as an AWS Lambda function behind API Gateway. It requires the DynamoDB tables `AuthorizedKeys` and `GarageCapacity` plus the appropriate AWS IAM permissions and API Gateway configuration. The frontend is a static occupancy page in `aws-app/fe/index.html`.

## Validation and limitations

Functional and integration testing covered the end-to-end authorization path from ESP32-CAM through Raspberry Pi, NB-IoT, VPS and AWS. Observed scenarios include denial of a repeated IN request, granting a subsequent OUT request and updating the backend state. A separate controlled test simulated a lost UDP reply and checked retransmission with the same UUID and deduplicated processing at the gateway.

**No measured large-sample reliability percentage or end-to-end latency benchmark is claimed.** In particular, the prototype does not independently confirm physical vehicle passage, does not include a production barrier actuator, does not provide a complete audit trail or protect against copying of a static QR token. Occupancy is updated based on accepted authorization events, not verified vehicle movements.

## Repository layout

This repository includes four Git submodules pointing to the component repositories. Clone them together:

```bash
git clone --recurse-submodules https://github.com/chodec/bachelor-thesis-nbiot-udp-gateway.git
```

If already cloned:

```bash
git submodule update --init --recursive
```

## Context

Bachelor's thesis: *Návrh a implementace NB-IoT/UDP Gateway s převodem zpráv pro cílovou REST API aplikaci*. The implementation is intended to demonstrate the design and validation of a distributed IoT-to-REST integration gateway.
