<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=240&text=DAR&fontSize=100&fontColor=ffffff&color=0:09090f,50:312e81,100:6366f1&stroke=6366f1&animation=fadeIn&desc=Dope%20AI%20Runtime&descSize=22&descAlignY=68" width="100%"/>

<h1>DAR — Dope AI Runtime</h1>

<h3>Your models. Your agents. Your runtime.</h3>

<p>

  <img src="https://img.shields.io/badge/License-Apache%202.0-6366f1?style=flat-square" />

  <img src="https://img.shields.io/badge/Platform-iOS%20%7C%20iPadOS-111827?style=flat-square" />

  <img src="https://img.shields.io/badge/Status-Early%20Development-orange?style=flat-square" />

</p>

<p><strong>A local-first AI agent runtime built around mobile devices.</strong></p>

</div>

---

## ✦ What is DAR?

DAR (Dope AI Runtime) is an open-source platform designed to run AI agents locally on iPhone and iPad.

Your mobile device hosts the AI model and agent runtime. Other computers connect over your local network and provide additional capabilities, such as filesystem access, project management and controlled command execution.

DAR is designed to give users control over their models, agents, data and infrastructure.

---

## ✦ Architecture

```mermaid

flowchart TB

    subgraph MOBILE["DAR — iPhone / iPad"]

        UI["DAR App"]

        MODEL["Local Model Runtime"]

        AGENT["Agent Runtime"]

        MEMORY["Persistent Memory"]

        API["HTTP / WebSocket API"]

        UI --> AGENT

        AGENT <--> MODEL

        AGENT <--> MEMORY

        AGENT <--> API

    end

    subgraph COMPUTERS["Connected Computers"]

        PC1["Windows Client"]

        PC2["macOS Client"]

        PC3["Linux Client"]

    end

    API <--> PC1

    API <--> PC2

    API <--> PC3
## ✦ Core features

| Component | Purpose |
|:--|:--|
| Model Manager | Import and manage local AI models |
| Agent Manager | Install and configure agents |
| Agent Runtime | Execute autonomous agent workflows |
| Memory Engine | Preserve context and information |
| Session Manager | Manage conversations and sessions |
| Task Engine | Track and recover tasks |
| HTTP API | Connect external devices and applications |
| Desktop Client | Provide controlled computer tools |

---

## ✦ How it works

1. Launch DAR on your iPhone or iPad.
2. Load a compatible local AI model.
3. Import your own agent.
4. Start the DAR server.
5. Connect another computer over LAN.
6. Give the agent a task.
7. The agent plans and requests tools from the connected computer.
8. The computer executes authorized operations and returns results.

---

## ✦ API

DAR is designed around an API-first architecture.

Planned endpoint groups:

| Endpoint | Purpose |
|:--|:--|
| `/health` | Runtime status |
| `/models` | Model management |
| `/agents` | Agent management |
| `/chat` | Agent interaction |
| `/sessions` | Session management |
| `/memory` | Persistent memory |
| `/tasks` | Task management |
| `/tools` | Connected tools |
| `/events` | Runtime events |
| `/auth` | Authentication |

Streaming, WebSocket communication, reconnection and task recovery are part of the planned API design.

---

## ✦ Local-first philosophy

- No mandatory cloud services.
- No required subscriptions.
- No mandatory paid API keys.
- Local model execution.
- User-controlled data.
- Open-source components.
- Network access controlled by the user.

---
## ✦ Security

DAR is designed with explicit permissions and controlled execution.

- Client authentication.
- Filesystem access restrictions.
- Separate read, write, delete and execute permissions.
- Confirmation for sensitive operations.
- Configurable working directories.
- Activity logging.

Unrestricted computer access is not enabled by default.

---

## ✦ Roadmap

- [ ] Core iOS/iPadOS application
- [ ] Local model integration
- [ ] Agent package format
- [ ] Agent Manager
- [ ] Persistent memory
- [ ] Session management
- [ ] Task engine
- [ ] HTTP API
- [ ] WebSocket streaming
- [ ] Windows desktop client
- [ ] macOS desktop client
- [ ] Linux desktop client
- [ ] Permission management
- [ ] API documentation
- [ ] DAR PARTY! — future distributed runtime

> Roadmap items describe development goals, not completed features.

---

## ✦ Important limitations

iOS and iPadOS can suspend applications and restrict background execution. DAR cannot guarantee uninterrupted 24/7 operation on mobile devices.

The runtime must support interruption recovery, state persistence and reconnection.

---

## ✦ Contributing

Contributions, ideas and bug reports are welcome.

Please open an issue before submitting major architectural changes.

Third-party components must retain their original licenses and attribution.

---

## ✦ License

DAR is licensed under the [Apache License 2.0](LICENSE).

---

<div align="center">

### DAR — Dope AI Runtime

**Run your agents. Own your runtime.**

[GitHub](https://github.com/HayaraLV/DAR) · [Issues](https://github.com/HayaraLV/DAR/issues)

<sub>Built for local AI. Designed for freedom.</sub>

</div>
