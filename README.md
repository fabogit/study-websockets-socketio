# websockets-socketio

> A comprehensive real-time communication laboratory deconstructing RFC 6455 native WebSockets, Socket.io event-driven protocol abstractions, and a multi-tenant Slack clone.

**Inception (First Commit):** `2024-03-09` • **Batch / Horizon:** `batch-2024-h1` • **Architecture Domain:** `Bi-directional Real-Time Communication / WebSockets`

---

## 📌 Architecture & Overview

`websockets-socketio` is an architectural reference laboratory exploring full-duplex bi-directional communication across web browsers and Node.js runtimes. It contrasts the low-level native WebSocket protocol (RFC 6455) with higher-level event abstraction engines (Socket.io v4).

The repository is partitioned into 4 progressive milestones culminating in an enterprise Slack multi-tenant messaging architecture:

```
websockets-socketio/
├── 01_native-ws                   # RFC 6455 Primitives: Handshakes, TCP frame exchanges & raw ws client
├── 02_socket.IO                   # Socket.io Abstractions: Engine.IO polling fallback, heartbeats & events
├── 03_chat                        # Chat Infrastructure: Room join/leave semantics & broadcast routing
└── 04_slack/name-spaces           # Multi-Tenant Architecture: Namespaces, partitioned rooms & dynamic UI
```

* **Context:** Real-time communications laboratory built to benchmark native WebSocket performance against Socket.io, analyzing protocol overhead, frame buffering, and multi-tenant isolation patterns.
* **Key Patterns:**
  * **Protocol Upgrading:** Transitioning standard HTTP 1.1 `GET` requests to bidirectional WebSocket channels via `Upgrade: websocket` headers.
  * **Multi-Tenancy Namespaces:** Partitioning distinct organizational tenants into isolated Socket.io namespaces (`/wiki`, `/mozilla`, `/linux`) to prevent cross-tenant event leakage.
  * **Channel Room Partitioning:** Dynamically multiplexing sub-channels (e.g. `#general`, `#announcements`) within single TCP connections.
  * **Transport Fallbacks:** Leveraging Engine.IO long-polling fallback mechanisms to ensure connectivity behind restrictive enterprise corporate proxies.

---

## 🛠 Tech Stack

* **Streaming Protocols:** Native WebSockets (RFC 6455 via `ws`), Socket.io 4.x, Engine.IO
* **Runtime & Framework:** Node.js (>= 18), Express 4.x
* **Frontend:** Vanilla JavaScript (ES6+), HTML5 WebSockets API, CSS3
* **Tooling:** npm

---

## ✨ Features & Modules

* **Native WebSocket Implementation (`01_native-ws`):** Server-side frame decoding with `ws` and native browser `new WebSocket()` listeners.
* **Socket.io Core Architecture (`02_socket.IO`):** Custom event emitting (`socket.emit`), server acknowledgments, and connection state recovery.
* **Real-Time Group Chat (`03_chat`):** Broadcast messaging (`io.emit`), individual sockets (`socket.broadcast.emit`), and user join/disconnect alerts.
* **Slack Clone Suite (`04_slack`):** Interactive UI rendering dynamic namespace icon sidebars, room lists, active user counts, and message history streaming.

### Module Progression & Feature Matrix

| Module | Transport | Abstraction Layer | Key Architecture Concept |
|---|---|---|---|
| `01_native-ws` | Native WS (Port 8000) | `ws` package | Raw TCP frame parsing & protocol upgrades |
| `02_socket.IO` | Socket.io (Port 9000) | Socket.io / Engine.IO | Long-polling fallback & heartbeat pings |
| `03_chat` | Socket.io (Port 8000) | Socket.io Rooms | Global broadcast & selective room routing |
| `04_slack` | Socket.io (Port 8000) | Namespaces & Rooms | Multi-tenant multiplexed chat architecture |

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 18.0.0`
* npm `>= 8.0.0`

### Installation & Execution

Navigate to the desired module directory to install dependencies and launch the server:

```bash
# Clone the repository
git clone https://github.com/fabogit/study-websockets-socketio.git
cd study-websockets-socketio

# Example 1: Run Native WebSocket Server
cd 01_native-ws
npm install
node ws-node-api.js
# Open ws-browser-api.html in your browser

# Example 2: Run Slack Multi-Tenant Clone
cd ../04_slack/name-spaces
npm install
node namespaces.js
```

Open [http://localhost:8000](http://localhost:8000) in your browser to interact with the Slack multi-tenant interface.

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
