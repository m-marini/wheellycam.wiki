# WheellyCam Architecture

## 1. Application Description
WheellyCam is a real-time asynchronous computer vision server for robotic control. It acquires raw video feeds from a remote device via **HTTP**, isolates ArUco markers or QR codes using **OpenCV**, and publishes the calculated spatial coordinates back to the network via **MQTT** telemetry.

```mermaid
graph TD
    subgraph Remote_Device [Remote Hardware Device]
        HTTPD[Embedded httpd Server]
    end

    subgraph Server_Infrastructure [ArucoMarker Server]
        Engine[Server Engine]
        FSM{Capture FSM}
        Pool(Mat Pool)
    end

    Broker(MQTT Broker)

    Remote_Device -->|1. MQTT Heartbeat & URL| Broker
    Broker -->|2. Dispatch Configuration| Engine
    Engine -->|3. Async HTTP GET /capture| HTTPD
    HTTPD -->|4. Return Binary Image| Engine
    Engine ===>|Coordinate Lifecycle| FSM
    Engine -.->|Request/Release Memory| Pool
    Engine -->|5. Publish Results /am| Broker
```

---

## 2. Core Architectural Pillars

### 2.1. [Architectural Specification](01.-WheellyCam-Architecture)
*   **Encapsulated FSM:** State transitions (`Disconnected`, `Idle`, `Capturing`, `Closed`) are managed within a thread-safe `AtomicReference`.
*   **Inversion of Control (IoC):** States remain decoupled from configuration parsers by delegating fetcher setup to the context layer.

### 2.2. [Communication Protocols](Communication-Protocols)
*   **MQTT Signal Channel:** Subscribes to periodic device heartbeats to maintain connectivity awareness and resets the safety watchdog.
*   **HTTP Data Channel:** Bypasses the messaging broker for binary data transfers, polling the remote embedded `httpd` server directly.

### 2.3. [Performance & Pooling](Performance-Pooling)
*   **Latest Backpressure:** Enforces `onBackpressureLatest()` to drop lagging intermediate frames, ensuring zero queuing delays during steering.
