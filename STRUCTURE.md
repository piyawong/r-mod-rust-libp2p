# rust-libp2p Project Structure

This document provides a comprehensive overview of the rust-libp2p project structure, crate organization, and architectural patterns.

## Table of Contents

- [Overview](#overview)
- [Root Level Files](#root-level-files)
- [Cargo Workspace Structure](#cargo-workspace-structure)
- [Core Architecture](#core-architecture)
- [Transport Layer](#transport-layer)
- [Stream Multiplexers](#stream-multiplexers)
- [Application Protocols](#application-protocols)
- [Miscellaneous Utilities](#miscellaneous-utilities)
- [Examples](#examples)
- [Testing Structure](#testing-structure)
- [Build and CI Configuration](#build-and-ci-configuration)
- [Key Architectural Patterns](#key-architectural-patterns)
- [Platform and Feature Support](#platform-and-feature-support)
- [Dependency Relationships](#dependency-relationships)

## Overview

rust-libp2p is a modular peer-to-peer networking stack implemented in Rust. The project is organized as a Cargo workspace with **69 member crates**, providing:

- **Transports**: TCP, QUIC, WebSocket, WebRTC, UDS, DNS
- **Security**: Noise, TLS 1.3, Private Networks
- **Multiplexers**: Yamux, Mplex
- **Protocols**: Kademlia DHT, Gossipsub, Identify, Relay, AutoNAT, and more
- **Utilities**: Metrics, Connection Limits, Peer Store

**Workspace Configuration:**
- Rust version: 1.83.0
- Edition: 2021
- Resolver: 2

## Root Level Files

### Documentation & Guidelines

| File | Purpose |
|------|---------|
| `README.md` | Main project documentation with repository structure overview |
| `CONTRIBUTING.md` | Contribution guidelines, squash-merge policy, changelog requirements |
| `CHANGELOG.md` | Project-wide changelog |
| `ROADMAP.md` | Feature roadmap |
| `SECURITY.md` | Security policy and reporting guidelines |
| `docs/architecture.svg` | Visual architecture diagram |
| `docs/coding-guidelines.md` | Detailed architectural patterns (hierarchical state machines, polling conventions) |
| `docs/release.md` | Release process documentation |
| `docs/maintainer-handbook.md` | Maintainer instructions |

### Configuration Files

| File | Purpose |
|------|---------|
| `Cargo.toml` | Workspace configuration with 69 member crates |
| `Cargo.lock` | Dependency lock file for reproducible builds |
| `rustfmt.toml` | Code formatting with import reordering and doc comment wrapping |
| `clippy.toml` | Linting rules (disallows unbounded futures channels, enforces backpressure) |
| `deny.toml` | Dependency security auditing (advisory DB, license checking) |
| `.editorconfig` | Cross-editor configuration |
| `.git-blame-ignore-revs` | Ignore automated refactoring commits |

### CI/CD Configuration

- `.github/workflows/` - 9 CI/CD workflows
- `.github/pull_request_template.md` - PR template
- `.github/ISSUE_TEMPLATE/` - Issue templates

## Cargo Workspace Structure

The workspace contains **69 member crates** organized into several categories:

### Version Overview

- **libp2p (meta-crate)**: 0.56.1
- **libp2p-core**: 0.43.1
- **libp2p-swarm**: 0.47.0
- **libp2p-identity**: 0.2.12 (independently versioned)
- Most crates: 0.4x - 0.5x range (pre-1.0)
- Alpha/unstable: stream (0.4.0-alpha), webrtc (0.9.0-alpha.2)

## Core Architecture

### 1. libp2p-core (0.43.1)

**Location:** `/core/`

Foundation crate implementing Transport and StreamMuxer APIs.

**Key Modules:**
- `transport.rs` (20.5 KB) - Transport trait implementation
- `muxing.rs` - Stream multiplexing interface
- `connection.rs` - Connection handling
- `upgrade.rs` - Protocol upgrades
- `peer_record.rs` - Peer identity records
- `signed_envelope.rs` - Envelope signing
- `transport/` subdirectory with protocol upgrades
- `generated/` protobuf generated code

**Core Abstractions:**
- `Transport` - Network transport layer
- `StreamMuxer` - Stream multiplexing
- `UpgradeInfo` - Protocol upgrade information

### 2. libp2p-identity (0.2.12)

**Location:** `/identity/`

Standalone crate for peer identification with cryptographic key support.

**Features:** ed25519, ecdsa, rsa, secp256k1, serde

**Note:** Independently versioned to avoid breaking changes in core.

### 3. libp2p-swarm (0.47.0)

**Location:** `/swarm/`

Core networking abstraction for P2P applications.

**Key Modules:**
- `behaviour.rs` (24.9 KB) - NetworkBehaviour trait
- `connection.rs` (48 KB) - Connection management
- `handler.rs` (34.2 KB) - ConnectionHandler trait
- `dial_opts.rs` - Dial configuration
- `behaviour/`, `connection/`, `handler/` subdirectories

**Architecture:** Implements hierarchical state machine pattern.

### 4. libp2p-swarm-derive (=0.35.1)

**Location:** `/swarm-derive/`

Procedural macros for NetworkBehaviour (MUST stay locked to swarm version).

**Derives:** FromSwarm enum variant forwarding.

### 5. libp2p (0.56.1) - Meta Crate

**Location:** `/libp2p/`

Convenience wrapper exposing all components.

**Features:**
- `full` - Enables all protocols/transports (50+ features)
- Platform-specific dependencies (wasm32 vs native)

### 6. libp2p-swarm-test (0.6.0)

**Location:** `/swarm-test/`

Test harness and utilities for swarm-based code.

## Transport Layer

**Location:** `/transports/` (13 crates)

### Network Transports

| Crate | Version | Description | Platform |
|-------|---------|-------------|----------|
| `libp2p-tcp` | 0.44.0 | TCP transport | Native (tokio) |
| `libp2p-quic` | 0.13.0 | QUIC protocol (alpha) | Native (tokio) |
| `libp2p-uds` | 0.43.0 | Unix Domain Sockets | POSIX only |
| `libp2p-dns` | 0.44.0 | DNS resolution | Non-WASM |
| `libp2p-websocket` | 0.45.2 | WebSocket | Non-WASM |
| `libp2p-websocket-websys` | 0.5.0 | WebSocket for browser | wasm32 |
| `libp2p-webrtc` | 0.9.0-alpha.2 | WebRTC data channels | Native |
| `libp2p-webrtc-websys` | 0.4.0 | WebRTC in browser | wasm32 |
| `libp2p-webtransport-websys` | 0.5.1 | WebTransport | wasm32 |

### Security/Encryption Transports

| Crate | Version | Description | Use Case |
|-------|---------|-------------|----------|
| `libp2p-plaintext` | 0.43.0 | Unencrypted | Dev/testing only |
| `libp2p-noise` | 0.46.1 | Noise protocol encryption | Production |
| `libp2p-tls` | 0.6.2 | TLS 1.3 encryption | Production |
| `libp2p-pnet` | 0.26.0 | Private network encryption | Private networks |

## Stream Multiplexers

**Location:** `/muxers/` (3 crates)

| Crate | Version | Description |
|-------|---------|-------------|
| `libp2p-mplex` | 0.43.1 | Mplex multiplexing protocol |
| `libp2p-yamux` | 0.47.0 | Yamux multiplexing protocol |
| `muxers/test-harness` | - | Testing framework for muxers |

## Application Protocols

**Location:** `/protocols/` (14 crates)

### Discovery & Identification

| Crate | Version | Description | Features |
|-------|---------|-------------|----------|
| `libp2p-identify` | 0.47.0 | Peer capability exchange | metrics |
| `libp2p-mdns` | 0.48.0 | mDNS local discovery | tokio (non-WASM) |
| `libp2p-autonat` | 0.15.0 | NAT detection and hole-punching | - |
| `libp2p-rendezvous` | 0.17.0 | Rendezvous point protocol | - |

### Routing & DHT

| Crate | Version | Description | Features |
|-------|---------|-------------|----------|
| `libp2p-kad` | 0.49.0 | Kademlia DHT | serde, metrics |

### Messaging

| Crate | Version | Description | Features |
|-------|---------|-------------|----------|
| `libp2p-floodsub` | 0.47.0 | Flood-based pub/sub (simple) | - |
| `libp2p-gossipsub` | 0.50.0 | Gossip-based pub/sub (sophisticated) | metrics, wasm-bindgen |
| `libp2p-request-response` | 0.29.0 | Request-response pattern | cbor, json |

### Utility Protocols

| Crate | Version | Description | Features |
|-------|---------|-------------|----------|
| `libp2p-ping` | 0.47.0 | Connectivity testing | metrics |
| `libp2p-relay` | 0.21.1 | Relay/circuit switching | metrics |
| `libp2p-dcutr` | 0.14.0 | Direct connection upgrade through relay | metrics |
| `libp2p-upnp` | 0.6.0 | UPnP port mapping | tokio (non-WASM) |
| `libp2p-perf` | 0.4.0 | Performance testing protocol | - |
| `libp2p-stream` | 0.4.0-alpha | Stream multiplexing abstraction (alpha) | - |

## Miscellaneous Utilities

**Location:** `/misc/` (12 crates)

| Crate | Version | Description |
|-------|---------|-------------|
| `libp2p-allow-block-list` | 0.6.0 | Peer filtering |
| `libp2p-connection-limits` | 0.6.0 | Connection resource limits |
| `libp2p-memory-connection-limits` | 0.5.0 | Memory-based limits (non-WASM) |
| `libp2p-metrics` | 0.17.1 | Prometheus metrics collection |
| `libp2p-peer-store` | 0.1.0 | Peer information storage (alpha) |
| `multistream-select` | 0.13.0 | Protocol negotiation |
| `quick-protobuf-codec` | 0.3.1 | Protobuf encoding/decoding |
| `quickcheck-ext` | - | Extended quickcheck testing utilities |
| `rw-stream-sink` | 0.4.0 | Read/write stream wrapper |
| `webrtc-utils` | 0.4.0 | WebRTC helper utilities |
| `server` | 0.12.7 | Server framework/utilities |

## Examples

**Location:** `/examples/` (16 crates)

Fully functional example applications demonstrating protocol usage. Each example includes `Cargo.toml`, `src/`, and `README.md`.

### Example Applications

| Example | Description |
|---------|-------------|
| `autonat/` | AutoNAT protocol usage |
| `autonatv2/` | AutoNAT v2 protocol |
| `chat/` | Simple chat application |
| `dcutr/` | Direct connection upgrade through relay |
| `identify/` | Peer identification |
| `ping/` | Basic ping protocol |
| `relay-server/` | Relay server implementation |
| `rendezvous/` | Rendezvous point |
| `upnp/` | UPnP port mapping |
| `browser-webrtc/` | WebRTC in browser (WASM) |
| `ipfs-kad/` | Kademlia DHT |
| `ipfs-private/` | Private network setup |
| `distributed-key-value-store/` | KVS using Kademlia |
| `file-sharing/` | File sharing application |
| `metrics/` | Metrics collection |
| `stream/` | Stream protocol demo |

## Testing Structure

### Integration Tests

**interop-tests/**
- Cross-implementation compatibility tests
- Dockerized testing environment (`Dockerfile.native`, `Dockerfile.chromium`)
- Ping version pinning files for reproducibility
- README with testing instructions

### Specialized Tests

**hole-punching-tests/**
- DCUTr and relay hole-punching validation
- Single `main.rs` (11.2 KB) implementing comprehensive tests

### WASM Tests

**wasm-tests/webtransport-tests/**
- WebTransport in browser environment
- `run-all.sh` - Test execution script
- Full wasm32 target support

### Per-Crate Testing

- 49 `src/lib.rs` files across crates
- Each crate has integrated unit + integration tests
- CI runs all tests with `--all-features` and `--no-default-features`

## Build and CI Configuration

### CI/CD Workflows

**Location:** `.github/workflows/`

| Workflow | Description |
|----------|-------------|
| `ci.yml` | Main testing (matrix tests all crates with all/no features) |
| `cache-factory.yml` | Cache optimization |
| `cargo-audit.yml` | Dependency vulnerability scanning |
| `docker-image.yml` | Docker image building |
| `docs.yml` | Documentation generation |
| `interop-test.yml` | Cross-implementation testing |
| `generated-pr.yml` | Automated PR handling |
| `semantic-pull-request.yml` | Conventional commits enforcement |
| `stale.yml` | Stale issue management |

### Dependency Management

**deny.toml** - Security auditing with cargo-deny:
- Yanked crate warnings
- License allowlist (Apache-2.0, MIT, BSD, ISC, MPL-2.0, Unlicense, Zlib)
- Ring crate exception (ISC, MIT, OpenSSL)
- CVSS threshold: configurable

### Build Scripts

**Location:** `scripts/`

| Script | Purpose |
|--------|---------|
| `add-changelog-header.sh` | Changelog formatting |
| `build-interop-image.sh` | Docker image building |
| `ensure-version-bump-and-changelog.sh` | Release validation |
| `fix-unreachable-pub.py` | Lint fixing |
| `list-external-contributors.sh` | Contributor tracking |

## Key Architectural Patterns

### Hierarchical State Machines

Every major component implements the `poll()` method. State machines form a tree hierarchy:

```
Swarm
  ↓
NetworkBehaviour
  ↓
ConnectionHandler
  ↓
Transport/Muxer
```

**Used in:** Swarm, NetworkBehaviour, ConnectionHandler, all Transport/Muxer implementations

### Coding Guidelines

From `docs/coding-guidelines.md`:

1. **Bound everything** - Channels, queues, tasks must be bounded to prevent unbounded memory growth
2. **Prioritize local work** over remote work in poll loops
3. **Sequential execution** preferred unless proven slow
4. **No async recursion** - Use iteration
5. **Correlation IDs** - Allow correlating async responses to requests

### Feature Matrix

The `libp2p` meta-crate uses features to enable/disable components:

- **Protocol selection**: autonat, dcutr, dns, floodsub, gossipsub, identify, kad, mdns, ping, relay, rendezvous, request-response, upnp
- **Transport selection**: tcp, quic, websocket, webrtc-websys, webtransport-websys, uds
- **Security**: noise, tls, plaintext, pnet
- **Utilities**: metrics, memory-connection-limits, macros (swarm-derive)
- **Codecs**: cbor, json, serde
- **Crypto**: ed25519, ecdsa, rsa, secp256k1
- **Runtime**: tokio, wasm-bindgen

### Workspace Dependencies

- Centralized dependency versions in `workspace.dependencies`
- Allows `path = "..."` for local crates
- Patch section handles `libp2p-identity` special case

## Platform and Feature Support

### Native Platform Targets

- TCP, QUIC, DNS, UDS, WebSocket, Noise, TLS, mDNS, UPnP
- Stable, complete implementations
- Tokio async runtime integration

### WASM32 Browser Targets

- WebRTC (via browser APIs)
- WebTransport (via browser APIs)
- WebSocket (via browser APIs)
- Gossipsub with wasm-bindgen support
- No file system access, different timer APIs

### Security

- Rust version baseline: 1.83.0 (1.73.0 for libp2p-identity)
- No unsafe code in core abstractions
- Encryption: Noise, TLS 1.3 (via rustls), private networks
- Metrics available for intrusion detection

## Dependency Relationships

### Core Dependency Stack

```
Applications
   ↓
libp2p (meta-crate with feature selection)
   ↓
libp2p-swarm (behavior framework)
   ├─→ libp2p-core (transport/muxer traits)
   ├─→ libp2p-identity (crypto, keys)
   └─→ Protocols (kad, gossipsub, identify, etc.)
        ↓
   libp2p-core
        ↓
   Transport (tcp, quic, websocket, webrtc)
   Muxer (yamux, mplex)
   Upgrade (noise, tls, plaintext, pnet)
```

### Workspace Dependencies

- 40+ crates defined in `workspace.dependencies`
- Locked versions to prevent version mismatches
- Path dependencies for workspace members

## Project Statistics

- **Total Crates**: 69 (including examples)
- **Published Crates**: ~50 core crates (rest are examples/tests)
- **Protocols**: 14 application-level implementations
- **Transports**: 13 network and encryption implementations
- **Muxers**: 2 main implementations + test harness
- **Examples**: 16 complete runnable applications
- **Test Crates**: swarm-test, interop-tests, hole-punching-tests, wasm-tests
- **Lines of Code**: Estimated 100K+ across all crates

## Contribution Workflow

- **Squash-merge policy** - Clean commit history
- **Conventional commits** required (feat:, fix:, refactor:, etc.)
- **Changelog entries** mandatory for user-facing changes
- **Mergify automation** with "send-it" label for auto-merge
- **CI as self-service** - Fix issues before review
- **Lint checking** - Unreachable pub, pedantic, manual_let_else

## Directory Tree

```
rust-libp2p/
├── Cargo.toml                  # Workspace configuration (69 members)
├── Cargo.lock
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── ROADMAP.md
├── SECURITY.md
├── rustfmt.toml
├── clippy.toml
├── deny.toml
├── .editorconfig
├── .git-blame-ignore-revs
│
├── docs/                       # Documentation
│   ├── architecture.svg
│   ├── coding-guidelines.md
│   ├── release.md
│   └── maintainer-handbook.md
│
├── .github/                    # CI/CD configuration
│   ├── workflows/              # 9 workflow files
│   ├── pull_request_template.md
│   └── ISSUE_TEMPLATE/
│
├── scripts/                    # Build and release scripts
│   ├── add-changelog-header.sh
│   ├── build-interop-image.sh
│   ├── ensure-version-bump-and-changelog.sh
│   ├── fix-unreachable-pub.py
│   └── list-external-contributors.sh
│
├── core/                       # libp2p-core (0.43.1)
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── transport.rs
│       ├── muxing.rs
│       ├── connection.rs
│       ├── upgrade.rs
│       ├── peer_record.rs
│       └── signed_envelope.rs
│
├── identity/                   # libp2p-identity (0.2.12)
│   ├── Cargo.toml
│   └── src/
│
├── swarm/                      # libp2p-swarm (0.47.0)
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── behaviour.rs
│       ├── connection.rs
│       ├── handler.rs
│       └── dial_opts.rs
│
├── swarm-derive/               # libp2p-swarm-derive (=0.35.1)
│   ├── Cargo.toml
│   └── src/
│
├── swarm-test/                 # libp2p-swarm-test (0.6.0)
│   ├── Cargo.toml
│   └── src/
│
├── libp2p/                     # libp2p meta-crate (0.56.1)
│   ├── Cargo.toml
│   └── src/
│
├── transports/                 # Transport layer (13 crates)
│   ├── tcp/                    # libp2p-tcp
│   ├── quic/                   # libp2p-quic
│   ├── uds/                    # libp2p-uds
│   ├── dns/                    # libp2p-dns
│   ├── websocket/              # libp2p-websocket
│   ├── websocket-websys/       # libp2p-websocket-websys
│   ├── webrtc/                 # libp2p-webrtc
│   ├── webrtc-websys/          # libp2p-webrtc-websys
│   ├── webtransport-websys/    # libp2p-webtransport-websys
│   ├── plaintext/              # libp2p-plaintext
│   ├── noise/                  # libp2p-noise
│   ├── tls/                    # libp2p-tls
│   └── pnet/                   # libp2p-pnet
│
├── muxers/                     # Stream multiplexers (3 crates)
│   ├── mplex/                  # libp2p-mplex
│   ├── yamux/                  # libp2p-yamux
│   └── test-harness/           # Testing framework
│
├── protocols/                  # Application protocols (14 crates)
│   ├── identify/               # libp2p-identify
│   ├── mdns/                   # libp2p-mdns
│   ├── autonat/                # libp2p-autonat
│   ├── rendezvous/             # libp2p-rendezvous
│   ├── kad/                    # libp2p-kad
│   ├── floodsub/               # libp2p-floodsub
│   ├── gossipsub/              # libp2p-gossipsub
│   ├── request-response/       # libp2p-request-response
│   ├── ping/                   # libp2p-ping
│   ├── relay/                  # libp2p-relay
│   ├── dcutr/                  # libp2p-dcutr
│   ├── upnp/                   # libp2p-upnp
│   ├── perf/                   # libp2p-perf
│   └── stream/                 # libp2p-stream
│
├── misc/                       # Miscellaneous utilities (12 crates)
│   ├── allow-block-list/       # libp2p-allow-block-list
│   ├── connection-limits/      # libp2p-connection-limits
│   ├── memory-connection-limits/ # libp2p-memory-connection-limits
│   ├── metrics/                # libp2p-metrics
│   ├── peer-store/             # libp2p-peer-store
│   ├── multistream-select/     # multistream-select
│   ├── quick-protobuf-codec/   # quick-protobuf-codec
│   ├── quickcheck-ext/         # quickcheck-ext
│   ├── rw-stream-sink/         # rw-stream-sink
│   ├── webrtc-utils/           # webrtc-utils
│   └── server/                 # server
│
├── examples/                   # Example applications (16 crates)
│   ├── autonat/
│   ├── autonatv2/
│   ├── chat/
│   ├── dcutr/
│   ├── identify/
│   ├── ping/
│   ├── relay-server/
│   ├── rendezvous/
│   ├── upnp/
│   ├── browser-webrtc/
│   ├── ipfs-kad/
│   ├── ipfs-private/
│   ├── distributed-key-value-store/
│   ├── file-sharing/
│   ├── metrics/
│   └── stream/
│
├── interop-tests/              # Integration tests
│   ├── Cargo.toml
│   ├── Dockerfile.native
│   ├── Dockerfile.chromium
│   ├── README.md
│   ├── pkg/
│   └── src/
│
├── hole-punching-tests/        # Specialized tests
│   ├── Cargo.toml
│   └── src/main.rs
│
└── wasm-tests/                 # WASM tests
    └── webtransport-tests/
        ├── Cargo.toml
        ├── run-all.sh
        └── src/
```

---

**Last Updated:** 2025-11-14
**Project Version:** libp2p 0.56.1
**Total Crates:** 69
