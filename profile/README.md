# ⛵ Vela Track

Distributed real-time marine tracking and telemetry system for regattas and sailing vessels. The ecosystem captures onboard GPS positioning from sailboats, transmits data over long-range radio (LoRa) to a shore-based gateway, and displays every vessel live on an ultra-low-latency web dashboard.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    subgraph Sea ["🌊 At Sea (Sailboats)"]
        GPS["📡 u-blox M8 GPS"] --> ESP1["📟 ESP32 Tracker<br/>(tracker)"]
        ESP1 -- "LoRa RF" --> LORA_TX(("📶"))
    end

    subgraph Shore ["🏖️ On Shore (Base Station)"]
        LORA_RX(("📶")) -- "LoRa RF" --> ESP2["🖥️ ESP32-S3 Gateway<br/>(gateway)"]
    end

    subgraph Cloud ["☁️ Cloud (MQTT & GCP)"]
        ESP2 -- "MQTTS (TLS 8883)" --> BROKER[("☁️ EMQX Cloud<br/>Serverless")]
        BROKER -- "MQTTS (100 msg/s)" --> RUST["🦀 Rust Bridge + Web<br/>Cloud Run (dashboard)"]
        SECRET["🔐 Secret Manager"] -. "Credentials" .-> RUST
    end

    subgraph Client ["🌐 End User"]
        RUST -- "HTTP SSE<br/>(200ms Batch)" --> BROWSER["🗺️ Web Browser<br/>(Live Regatta Map)"]
    end
```

### Data Flow
1. **Capture & Transmission (At Sea):** The u-blox M8 GPS module collects coordinates, speed, and heading onboard each sailboat. The ESP32 microcontroller packs the telemetry (64 bytes) and transmits it over **LoRa** radio (1 packet/s per vessel).
2. **Reception & Bridging (On Shore):** The **ESP32-S3** base station receives LoRa packets from up to 100 sailboats simultaneously and publishes them over encrypted **MQTTS (TLS)** to the cloud broker.
3. **Distribution & Batching (Cloud):** The **Rust (Axum)** microservice hosted on **Google Cloud Run** subscribes to the MQTT topics, batches incoming events every **200ms**, and fans them out via **Server-Sent Events (SSE)** to all connected spectators.

---

## 📦 Ecosystem Repositories

| Repository | Layer | Core Stack | Description |
| :--- | :--- | :--- | :--- |
| **[`tracker`](https://github.com/vela-track/vela-track-tracker)** | Edge / Embedded | C++ / ESP-IDF, u-blox M8, LoRa | Firmware installed onboard sailboats for GPS acquisition and LoRa RF transmission. |
| **[`gateway`](https://github.com/vela-track/vela-track-gateway)** | Shore Gateway | C++ / ESP-IDF, ESP32-S3, LoRa, MQTTS | Shore-based receiver station that bridges LoRa packets into secure MQTT messages. |
| **[`dashboard`](https://github.com/vela-track/vela-track-dashboard)** | Backend & Frontend | Rust (Axum, Tokio), HTML5, JS, SSE | High-throughput SSE streaming server (200ms batching) and real-time web tracking UI. |
| **[`infra`](https://github.com/vela-track/vela-track-infra)** | Infrastructure (IaC) | Terraform, Google Cloud Platform | Automated provisioning of Cloud Run, Artifact Registry, Secret Manager, and IAM. |

---

## ⚡ Technical Highlights

* **Low Power & Long Range:** Offshore-to-shore LoRa communication works independently of cellular 4G/5G coverage across the regatta course.
* **Cloud Efficiency:** Rust backend runs with a ~15 MB RAM footprint and aggregates events every 200ms, preventing browser DOM bottlenecks even with 100 sailboats transmitting simultaneously.
* **Serverless Architecture:** Automatically scales to zero outside training or regatta hours, keeping operational costs minimal.
