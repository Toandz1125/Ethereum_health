# Ethereum Node Infrastructure and Health Monitoring

Private Ethereum node deployment, monitoring, and development environment built on top of [go-ethereum (geth)](https://github.com/ethereum/go-ethereum) — the official Golang execution layer implementation of the Ethereum protocol.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [Building Geth](#building-geth)
  - [Running the Node](#running-the-node)
  - [Monitoring Setup](#monitoring-setup)
- [Executables](#executables)
- [Configuration](#configuration)
  - [Node Configuration](#node-configuration)
  - [Prometheus Monitoring](#prometheus-monitoring)
  - [Docker Deployment](#docker-deployment)
- [API Interfaces](#api-interfaces)
- [Health Monitoring](#health-monitoring)
- [Development](#development)
  - [Workload Testing](#workload-testing)
  - [Keeper (zkVM Guest)](#keeper-zkvm-guest)
  - [Code Guidelines](#code-guidelines)
- [Hardware Requirements](#hardware-requirements)
- [License](#license)

---

## Overview

This repository contains the infrastructure and configuration for running an Ethereum full node with integrated health monitoring. It is based on **go-ethereum v1.17.3** (unstable/master branch) and includes:

- **Full Ethereum Node** — A `geth` instance connected to the Ethereum network (Mainnet, Holesky testnet, or private networks)
- **Prometheus Monitoring** — Metrics scraping from the geth node's debug endpoint for real-time performance and health tracking
- **Stateless Validation (Keeper)** — A specialized tool for validating stateless execution of Ethereum blocks, designed for zkVM environments
- **Workload Testing** — An RPC testing tool for verifying node functionality against live networks

---

## Architecture

```
┌───────────────────────────────────────────────────────┐
│                   Infrastructure                       │
│                                                       │
│  ┌─────────────┐     ┌─────────────┐                  │
│  │   Geth Node  │────▶│  Prometheus  │                 │
│  │  (port 30303)│     │  (port 9090) │                 │
│  │              │     └──────────────┘                 │
│  │  JSON-RPC    │                                     │
│  │  (port 8545) │◀──── External / DApp Requests       │
│  │              │                                     │
│  │  Metrics     │                                     │
│  │  (port 6060) │────▶  /debug/metrics/prometheus     │
│  └──────────────┘                                     │
└───────────────────────────────────────────────────────┘
```

| Component    | Port  | Protocol  | Description                                |
|:-------------|:------|:----------|:-------------------------------------------|
| **P2P**      | 30303 | TCP/UDP   | Ethereum peer-to-peer networking           |
| **JSON-RPC** | 8545  | HTTP      | API for DApps, wallets, and tooling        |
| **WebSocket**| 8546  | WS        | Real-time subscriptions and event streams  |
| **Metrics**  | 6060  | HTTP      | Prometheus-compatible metrics endpoint     |
| **Prometheus**| 9090 | HTTP      | Metrics aggregation and query engine       |

---

## Project Structure

```
Eth/
├── README.md                    # This file
├── prometheus.yml               # Prometheus scrape configuration
├── Ethereum_health.pdf          # Ethereum node health documentation
├── Ethereum_health.docx         # Ethereum node health documentation (source)
└── go-ethereum/                 # Go-Ethereum (geth) source code
    ├── cmd/
    │   ├── geth/                # Main Ethereum CLI client
    │   ├── clef/                # Standalone signing tool
    │   ├── abigen/              # ABI Go binding generator
    │   ├── evm/                 # EVM bytecode debugger
    │   ├── devp2p/              # P2P networking utilities
    │   ├── keeper/              # Stateless block validator (zkVM guest)
    │   ├── workload/            # RPC workload testing tool
    │   ├── blsync/              # BLS sync utility
    │   ├── era/                 # Era archive tool
    │   ├── ethkey/              # Key management tool
    │   ├── fetchpayload/        # Payload fetching utility
    │   └── rlpdump/             # RLP data decoder
    ├── core/                    # Core blockchain logic
    ├── eth/                     # Ethereum protocol implementation
    ├── consensus/               # Consensus engine
    ├── crypto/                  # Cryptographic primitives
    ├── p2p/                     # Peer-to-peer networking
    ├── rpc/                     # RPC framework
    ├── trie/                    # Merkle Patricia Trie
    ├── accounts/                # Account management
    ├── miner/                   # Block mining/building
    ├── node/                    # Node lifecycle management
    ├── metrics/                 # Metrics collection
    ├── docs/                    # Audits and postmortems
    ├── Dockerfile               # Docker image build
    ├── Makefile                 # Build automation
    └── ...
```

---

## Prerequisites

| Dependency | Version   | Purpose                          |
|:-----------|:----------|:---------------------------------|
| **Go**     | ≥ 1.24    | Build and compile geth           |
| **GCC**    | Any       | CGo compilation (required by geth) |
| **Git**    | Any       | Source management                |
| **Docker** | ≥ 20.x    | Container deployment (optional)  |
| **Prometheus** | ≥ 2.x | Metrics monitoring (optional)    |

---

## Getting Started

### Building Geth

```bash
# Clone and navigate to the source
cd Eth/go-ethereum

# Build geth binary only
make geth

# Build all executables (geth, clef, evm, abigen, etc.)
make all
```

The compiled binaries will be placed in `./build/bin/`.

### Running the Node

**Mainnet (snap sync):**
```bash
./build/bin/geth console
```

**Holesky Testnet:**
```bash
./build/bin/geth --holesky console
```

**With metrics enabled for Prometheus:**
```bash
./build/bin/geth \
  --metrics \
  --metrics.addr 0.0.0.0 \
  --metrics.port 6060 \
  --http \
  --http.addr 0.0.0.0 \
  --http.port 8545 \
  --http.api eth,net,web3,debug \
  console
```

### Monitoring Setup

1. **Start Prometheus** using the provided configuration:

```bash
# Using Docker
docker run -d \
  --name prometheus \
  --network=host \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus

# Or with a local Prometheus installation
prometheus --config.file=prometheus.yml
```

2. **Access Prometheus UI** at [http://localhost:9090](http://localhost:9090)

3. The geth node metrics endpoint is configured at `172.31.137.243:6060` — update `prometheus.yml` if your node runs on a different address.

---

## Executables

| Command         | Description |
|:----------------|:------------|
| **`geth`**      | Main Ethereum CLI client. Entry point into the Ethereum network (mainnet, testnet, or private). Supports full node, archive node, and light node modes. Exposes JSON-RPC over HTTP, WebSocket, and IPC. |
| **`clef`**      | Standalone signing tool, can serve as a backend signer for `geth`. |
| **`abigen`**    | Generates type-safe Go bindings from Ethereum contract ABIs. |
| **`evm`**       | Developer utility for isolated EVM bytecode execution and opcode debugging. |
| **`devp2p`**    | Utilities for interacting with nodes at the networking layer. |
| **`keeper`**    | Stateless block execution validator designed to run as a zkVM guest. |
| **`workload`**  | RPC workload testing tool for verifying node correctness against live networks. |
| **`rlpdump`**   | Converts binary RLP dumps to human-readable hierarchical format. |

---

## Configuration

### Node Configuration

As an alternative to CLI flags, pass a TOML configuration file:

```bash
geth --config /path/to/config.toml
```

Export current configuration:
```bash
geth --your-flags dumpconfig
```

### Prometheus Monitoring

The `prometheus.yml` at the project root defines two scrape targets:

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: prometheus          # Self-monitoring
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: ethereum            # Geth node metrics
    metrics_path: /debug/metrics/prometheus
    static_configs:
      - targets: ["172.31.137.243:6060"]
```

> **Note:** Update the `targets` IP address to match your geth node's host address.

### Docker Deployment

**Quick Start:**
```bash
docker run -d --name ethereum-node \
  -v /path/to/data:/root \
  -p 8545:8545 -p 30303:30303 \
  ethereum/client-go
```

**Build from source:**
```bash
cd go-ethereum
docker build -t geth-custom .
```

---

## API Interfaces

Geth exposes a JSON-RPC API accessible via multiple transports:

| Transport    | Default | Flag to Enable | Use Case |
|:-------------|:--------|:---------------|:---------|
| **IPC**      | Enabled | `--ipcpath`    | Local process communication |
| **HTTP**     | Disabled| `--http`       | Remote access, DApps |
| **WebSocket**| Disabled| `--ws`         | Real-time subscriptions |

**Key HTTP-RPC flags:**
```
--http                     Enable HTTP-RPC server
--http.addr <address>      Listening interface (default: localhost)
--http.port <port>         Listening port (default: 8545)
--http.api <apis>          Enabled APIs (default: eth,net,web3)
--http.corsdomain <domains> CORS allowed origins
```

> ⚠️ **Security:** Exposing HTTP/WS APIs to the internet can be dangerous. Always use firewalls, VPNs, or restrict `--http.corsdomain` appropriately.

---

## Health Monitoring

The project includes Ethereum node health documentation (`Ethereum_health.pdf` / `Ethereum_health.docx`) covering node performance, sync status, and operational metrics.

Key metrics available via Prometheus:

| Metric Category      | Description                                       |
|:---------------------|:--------------------------------------------------|
| **Sync Progress**    | Current block, highest block, sync percentage     |
| **Peer Count**       | Number of connected peers                         |
| **Chain Head**       | Latest block number and timestamp                 |
| **Transaction Pool** | Pending/queued transaction counts                 |
| **Database**         | LevelDB/Pebble compaction stats and disk usage    |
| **P2P Network**      | Inbound/outbound bandwidth and latency            |
| **RPC**              | Request counts, latencies, and error rates        |

---

## Development

### Workload Testing

The `workload` tool runs RPC conformance tests against a live, fully-synced node:

```bash
# Run all tests against Sepolia
./build/bin/workload test --sepolia http://host:8545

# Run specific tests
./build/bin/workload test --sepolia --run History/getBlockBy http://host:8545

# Trace tests (require archive node)
./build/bin/workload test --sepolia --archive --run Trace/Block http://host:8545
```

### Keeper (zkVM Guest)

The `keeper` command validates stateless block execution in zero-knowledge VM environments:

```bash
# Build with example data
go build -tags "example" ./cmd/keeper

# Build for Ziren zkVM (MIPS ISA)
GOOS=linux GOARCH=mipsle GOMIPS=softfloat go build -tags "ziren" ./cmd/keeper
```

### Code Guidelines

- Format with `gofmt` and `goimports` before committing
- Run `make all` to ensure all commands compile
- Run tests: `go run ./build/ci.go test`
- Run linter: `go run ./build/ci.go lint`
- Commit message format: `<package>: description` (e.g., `core/vm: fix stack overflow`)

---

## Hardware Requirements

### Minimum
- CPU: 4+ cores
- RAM: 8 GB
- Storage: 1 TB free (SSD recommended)
- Network: 8 Mbit/s download

### Recommended
- CPU: 8+ cores (fast clock speed)
- RAM: 16+ GB
- Storage: High-performance NVMe SSD with 1+ TB free
- Network: 25+ Mbit/s download

---

## License

The go-ethereum library (all code outside `cmd/`) is licensed under the [GNU Lesser General Public License v3.0](https://www.gnu.org/licenses/lgpl-3.0.en.html).

The go-ethereum binaries (all code inside `cmd/`) are licensed under the [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html).
