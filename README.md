# 🚀 System Monitoring Agent & Grafana Datasource

[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

A high-performance system monitoring agent built with **Rust**, featuring seamless **Grafana** integration and real-time metric collection.

---

## 📋 Table of Contents
- [About the Project](#-about-the-project)
- [Key Features](#-key-features)
- [Tech Stack](#️-tech-stack)
- [Getting Started](#-getting-started)
- [Usage & API](#-usage)
- [Configuration](#-configuration)
- [Project Structure](#-project-structure)
- [Roadmap](#-roadmap)

---

## 📋 About the Project

This monitoring agent is designed to collect real-time data for CPU, memory, disk, network, and processes. It exposes this data via a REST API, optimized for visualization with Grafana using the JSON API datasource.

### ✨ Key Features
- ⚡ **Real-time Monitoring**: System metrics capture at 5-second intervals.
- 📊 **Grafana Ready**: Native compatibility with the JSON API Datasource.
- 🔐 **Robust Security**: Token-based (Bearer) and Query Parameter authentication.
- 💾 **Timeline Storage**: Time-series data persisted in efficient JSON structures.
- 🌐 **RESTful API**: Clean and documented endpoints for data retrieval.
- 🖥️ **Built-in UI**: Simple HTML dashboard for immediate system overview.
- 📈 **24h History**: Stores up to 288 snapshots (one full day of data).

---

## 🛠️ Tech Stack

- **Backend**: [Rust](https://www.rust-lang.org/) 🦀
  - [Axum](https://github.com/tokio-rs/axum) (Web Framework)
  - [Tokio](https://tokio.rs/) (Async Runtime)
  - [sysinfo](https://github.com/GuillaumeGomez/sysinfo) (System Metrics)
- **Plugin/Frontend**: TypeScript & React
  - Grafana Plugin Infrastructure
  - Node.js v25
- **Automation**: [Mage](https://magefile.org/) (Go-based)
  - Cross-platform build support

---

## 📦 Getting Started

### Prerequisites
- **Rust** (Latest stable)
- **Node.js** >= 22
- **Go** >= 1.21 (for Mage operations)
- **Docker** (Optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/1DeliDolu/monitoring_garafana_datasource_rust_go_typescript.git
   cd monitoring_garafana_datasource_rust_go_typescript
   ```

2. **Setup Environment**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Launch the Agent**
   ```bash
   cargo run
   ```

4. **Build Grafana Plugin** (Optional)
   ```bash
   cd monitoring-pehlione-datasource
   npm install && npm run build
   ```

---

## 🚀 Usage

### API Endpoints
Default context: `http://localhost:7000`

#### Current Status
`GET /api/system?api_key=your_key`
```json
{
  "timestamp": 1760880641538,
  "hostname": "Musta",
  "cpu_usage_pct": 25.5,
  "memory_total_bytes": 16777216000,
  "memory_used_bytes": 8388608000,
  "disk_usage_pct": 45.2,
  "process_count": 156
}
```

#### Other Endpoints
- `GET /api/snapshots`: Retrieve time-series history for Grafana.
- `GET /api/history?limit=100`: Get paginated memory history.
- `GET /ui`: Access the built-in web dashboard.

---

## ⚙️ Configuration

Configure the agent via the `.env` file:

| Variable | Description | Default |
| :--- | :--- | :--- |
| `SYSTEM_API_KEY` | API Authentication Token | - |
| `API_BIND_ADDRESS` | Host and Port | `127.0.0.1:7000` |
| `COLLECTION_INTERVAL_SECS` | Polling Frequency | `5` |
| `HISTORY_LIMIT` | Max Snapshots Retained | `288` (24h) |
| `SNAPSHOT_DIR` | Storage Directory | `data/snapshots` |

---

## 🔐 Security
The API supports two authentication methods:
1. **Bearer Token**: `Authorization: Bearer <TOKEN>`
2. **Query Parameters**: `api_key`, `api_token`, `token`, or `key`.

---

## 📁 Project Structure
```text
.
├── src/                    # Rust Backend Logic
│   ├── main.rs            # Entry Point
│   ├── api.rs             # REST Endpoints
│   ├── collector.rs       # System Metric Gathering
│   └── storage.rs         # JSON Persistence
├── data/snapshots/        # Time-series JSON data
├── monitoring-pehlione-datasource/  # Grafana Plugin Source
└── Cargo.toml            # Rust Dependencies
```

---

## 🗺️ Roadmap
- [ ] Direct Grafana Plugin integration enhancements
- [ ] Alerting System (Webhooks/Email)
- [ ] Database support (PostgreSQL/InfluxDB)
- [ ] Docker Container & Kubernetes metrics
- [ ] Multi-host centralized monitoring

---

## 📄 License
Distributed under the **MIT License**.

## 👤 Author
- GitHub: [@1DeliDolu](https://github.com/1DeliDolu)
