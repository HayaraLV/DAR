<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=280&text=DAR&fontSize=110&fontColor=ffffff&color=0:050510,25:171044,55:3730a3,80:4f46e5,100:818cf8&stroke=818cf8&animation=fadeIn&desc=DOPE%20AI%20RUNTIME&descSize=20&descColor=c7d2fe&descAlignY=68" width="100%"/>

<br/>

<h1>DAR</h1>

<h3>DOPE AI RUNTIME</h3>

<p>
  <strong>Your AI. Your Agents. Your Infrastructure.</strong>
</p>

<p>
  A local-first autonomous AI runtime.<br/>
  Hosted on mobile. Extended by your computers.
</p>

<br/>

<a href="https://github.com/HayaraLV/DAR">
  <img src="https://img.shields.io/badge/EXPLORE-DAR-6366f1?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="LICENSE">
  <img src="https://img.shields.io/badge/LICENSE-APACHE%202.0-8b5cf6?style=for-the-badge"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/PLATFORM-iOS%20%7C%20iPadOS-111827?style=flat-square"/>
<img src="https://img.shields.io/badge/ARCHITECTURE-LOCAL--FIRST-312e81?style=flat-square"/>
<img src="https://img.shields.io/badge/STATUS-EARLY%20DEVELOPMENT-orange?style=flat-square"/>
<img src="https://img.shields.io/badge/CLOUD-NOT%20REQUIRED-4338ca?style=flat-square"/>

<br/><br/>

</div>

---

<div align="center">

### THE RUNTIME IS YOURS.

**No mandatory cloud. No locked ecosystem. No dependency on proprietary AI platforms.**

---

## ✦ Overview

DAR is built around three main layers:

| Layer | Responsibility |
|:--|:--|
| Mobile Runtime | Hosts models, agents and persistent state |
| Agent Engine | Handles reasoning, planning and tool orchestration |
| Desktop Clients | Execute authorized operations on connected computers |

The mobile device remains the central intelligence and orchestration layer. Connected computers act as execution environments.

## ✦ Core Architecture

### 1. Model Runtime

The model runtime manages local inference.

Its responsibilities include:

- Loading and unloading models.
- Model selection and configuration.
- Inference backend integration.
- Generation settings.
- Runtime status and resource monitoring.
- Context management.

DAR aims to support multiple inference engines instead of depending on a single implementation.

### 2. Agent Runtime

An agent is not simply a system prompt.

It is a portable, configurable component that defines how an AI system behaves and interacts with its environment.

An agent may contain:

- Metadata and identity.
- Instructions and behavioral configuration.
- Tool requirements.
- Model compatibility information.
- Runtime dependencies.
- Memory configuration.

Users bring their own agents and decide how they operate.

### 3. Memory Engine

DAR is designed to provide persistent memory across sessions.

Planned capabilities:

- Persistent facts and context.
- Project-specific information.
- Task history.
- Searchable memory.
- Context retrieval.
- Independent agent memory.

### 4. Task Engine

Tasks should survive interruptions whenever possible.

The task engine is intended to provide:

- Task creation and tracking.
- Execution state persistence.
- Progress reporting.
- Failure handling.
- Recovery after reconnection.
- Task history.

## ✦ Desktop Execution

DAR clients connect to the mobile runtime through the local network.

They expose explicitly authorized tools to agents.

| Capability | Description |
|:--|:--|
| Filesystem | Read and write permitted files |
| Terminal | Execute approved commands |
| Projects | Work inside selected project directories |
| System | Retrieve selected system information |
| Browser | Integrate browser automation tools |

Desktop clients do not need to host an AI model.

The model and agent orchestration remain on the mobile device.

## ✦ HTTP API

The API is a fundamental part of DAR, not an optional add-on.

It is intended to expose runtime functionality to external clients and applications.

Planned endpoint groups:

| Endpoint | Description |
|:--|:--|
| `/health` | Runtime health and status |
| `/models` | Model management |
| `/agents` | Agent management |
| `/chat` | Agent interaction |
| `/sessions` | Session operations |
| `/memory` | Memory operations |
| `/tasks` | Task management |
| `/tools` | Tool registration and execution |
| `/events` | Runtime events |
| `/auth` | Client authentication |

Planned communication capabilities:

- REST API.
- Streaming responses.
- WebSocket communication.
- Client reconnection.
- Task recovery.
- API versioning.
- OpenAPI documentation.

These interfaces are part of the planned architecture and are not yet claimed as implemented.

## ✦ Security Model

DAR is designed around explicit user authorization.

Security principles:

- Authenticated desktop clients.
- Explicit filesystem permissions.
- Separate read, write, delete and execute permissions.
- Configurable working directories.
- Confirmation for sensitive operations.
- Execution restrictions.
- Activity logging.

No unrestricted filesystem or command access should be granted by default.

## ✦ Local-First Principles

DAR follows several core principles:

1. **Ownership** — users control their models, agents and data.
2. **Local execution** — cloud infrastructure is not mandatory.
3. **Extensibility** — agents and tools should be replaceable.
4. **Interoperability** — external applications can integrate through the API.
5. **Transparency** — security permissions and execution should be understandable.
6. **Portability** — the architecture should support different devices and operating systems.

## ✦ Platform Limitations

DAR targets iOS and iPadOS as its primary runtime platforms.

Apple operating systems may suspend applications, restrict background networking and reclaim memory.

Uninterrupted 24/7 execution cannot be guaranteed.

DAR must account for interruptions through persistent state, task recovery and reconnection mechanisms.

## ✦ Roadmap

### Foundation

- [ ] Core iOS/iPadOS application
- [ ] Local inference integration
- [ ] Model Manager
- [ ] Agent package specification
- [ ] Agent Manager
- [ ] Agent Runtime

### Runtime Infrastructure

- [ ] Persistent memory
- [ ] Session management
- [ ] Task engine
- [ ] State persistence
- [ ] Interruption recovery

### Connectivity

- [ ] HTTP server
- [ ] REST API
- [ ] WebSocket streaming
- [ ] Client authentication
- [ ] Windows client
- [ ] macOS client
- [ ] Linux client

### Ecosystem

- [ ] Tool integrations
- [ ] Agent compatibility system
- [ ] API documentation
- [ ] Developer documentation
- [ ] DAR PARTY!

> Roadmap items represent development goals, not completed features or guaranteed release dates.

## ✦ Contributing

DAR is an open-source project.

Contributions, bug reports, ideas and architectural discussions are welcome.

Before submitting major changes, please open an issue to discuss the proposed implementation.

Third-party dependencies must retain their original licenses and required attribution.

## ✦ License

DAR is distributed under the Apache License 2.0.

See [LICENSE](LICENSE) for details.

---

## ✦ DAR

**Run your agents. Own your runtime.**

[Repository](https://github.com/HayaraLV/DAR) · [Issues](https://github.com/HayaraLV/DAR/issues) · [Discussions](https://github.com/HayaraLV/DAR/discussions)

---
