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

## 🧬 Overview

DAR consists of three architectural layers:

| Layer | Responsibility |
|:--|:--|
| Mobile Runtime | Hosts models, agents and persistent state |
| Agent Engine | Handles reasoning, planning and orchestration |
| Desktop Clients | Execute authorized operations on connected computers |

The mobile device remains the central runtime. Connected computers provide additional execution capabilities.

## ⚙️ Core Architecture

### Model Runtime

Manages local model inference, configuration and resource allocation.

| Component | Responsibility |
|:--|:--|
| Model Loader | Loads and unloads models |
| Inference Engine | Executes model inference |
| Model Manager | Handles model selection and configuration |
| Resource Monitor | Tracks runtime resource usage |
| Context Manager | Manages model context |

### Agent Runtime

An agent is a portable component defining how an AI system behaves and interacts with its environment.

| Component | Responsibility |
|:--|:--|
| Identity | Agent metadata and configuration |
| Instructions | Behavioral rules and system instructions |
| Tools | Available capabilities |
| Compatibility | Model and runtime requirements |
| Memory | Agent-specific persistent context |

### Memory Engine

Provides persistent information across sessions.

| Capability | Description |
|:--|:--|
| Persistent Storage | Stores facts and context |
| Project Context | Preserves project-specific information |
| History | Maintains task history |
| Retrieval | Finds relevant stored information |
| Agent Isolation | Separates agent memory |

### Task Engine

Manages task execution and state persistence.

| Capability | Description |
|:--|:--|
| Execution | Starts and manages tasks |
| Persistence | Saves execution state |
| Monitoring | Tracks task progress |
| Recovery | Restores interrupted tasks |
| History | Maintains task records |

## 🌐 Desktop Execution

Desktop clients connect to the mobile runtime through the local network.

| Capability | Description |
|:--|:--|
| Filesystem | Read and write permitted files |
| Terminal | Execute approved commands |
| Projects | Work inside selected directories |
| System | Retrieve selected system information |
| Browser | Integrate browser automation |

Desktop clients provide execution capabilities without requiring their own AI models.

## 🔌 HTTP API

The API exposes runtime functionality to external clients and applications.

| Endpoint | Description |
|:--|:--|
| `/health` | Runtime status |
| `/models` | Model management |
| `/agents` | Agent management |
| `/chat` | Agent interaction |
| `/sessions` | Session operations |
| `/memory` | Memory operations |
| `/tasks` | Task management |
| `/tools` | Tool registration and execution |
| `/events` | Runtime events |
| `/auth` | Client authentication |

### Communication

REST API, streaming responses, WebSocket communication, client reconnection, task recovery, API versioning and OpenAPI documentation are part of the planned architecture.

## 🔐 Security

DAR follows an explicit permission model.

| Area | Approach |
|:--|:--|
| Authentication | Registered and authenticated clients |
| Filesystem | Restricted directory access |
| Permissions | Separate read, write, delete and execute permissions |
| Sensitive Actions | Explicit user confirmation |
| Execution | Controlled command execution |
| Auditing | Activity logging |

Unrestricted filesystem or command access is not enabled by default.

## 🏠 Local-First Principles

| Principle | Description |
|:--|:--|
| Ownership | Users control their models, agents and data |
| Local Execution | Cloud infrastructure is not mandatory |
| Extensibility | Agents and tools can be replaced |
| Interoperability | External applications integrate through the API |
| Transparency | Permissions and execution remain understandable |
| Portability | Designed for different devices and operating systems |

## 📱 Platform Limitations

DAR targets iOS and iPadOS as its primary runtime platforms.

Apple operating systems may suspend applications, restrict background networking and reclaim memory.

Uninterrupted 24/7 execution cannot be guaranteed.

DAR must account for interruptions through persistent state, task recovery and reconnection mechanisms.

## 🤝 Contributing

DAR is an open-source project.

Contributions, bug reports, ideas and architectural discussions are welcome.

Third-party dependencies must retain their original licenses and attribution requirements.

## 📜 License

DAR is distributed under the Apache License 2.0.

See [LICENSE](LICENSE) for details.

---

## ⚡ DAR — Dope AI Runtime

**Run your agents. Own your runtime.**

[Repository](https://github.com/HayaraLV/DAR) · [Issues](https://github.com/HayaraLV/DAR/issues) · [Discussions](https://github.com/HayaraLV/DAR/discussions)

<sub>DAR is provided "as is", without warranties of any kind. The developers are not responsible for hardware damage, data loss, device instability, or other issues resulting from the use of DAR, its components, or third-party models. Users are responsible for ensuring their devices meet the required hardware and software specifications.</sub>
