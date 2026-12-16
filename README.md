 <div align="center">

DAR

Dope AI Runtime

Your device. Your models. Your agents. Your rules.

An open-source, local-first runtime for running AI agents with local models — hosted on your iPhone or iPad, connected to the devices you choose.

<br>
</div>

⸻

What is DAR?

DAR (Dope AI Runtime) is an open-source platform designed to make autonomous AI agents work with local models and real tools — without depending on paid APIs, mandatory cloud services, or external accounts.

DAR is built around a simple idea:

Your mobile device runs the intelligence. Your other devices provide the capabilities.

The iOS/iPadOS application acts as the central runtime: it hosts the local model, runs the agent, manages memory and tasks, and exposes an HTTP API.

Other devices can connect to DAR and provide tools such as filesystem access, terminal execution, and project operations — with explicit permissions.

Architecture

flowchart TB
    subgraph MOBILE["DAR Mobile · iOS / iPadOS"]
        UI["DAR Interface"]
        MODEL["Local Model Runtime"]
        AGENT["Agent Runtime"]
        MEMORY["Memory Engine"]
        TASKS["Task & Session Manager"]
        API["HTTP / WebSocket API"]
        UI --> AGENT
        AGENT <--> MODEL
        AGENT <--> MEMORY
        AGENT <--> TASKS
        AGENT <--> API
    end
    subgraph DEVICES["Connected Devices"]
        PC["DAR Client · Windows"]
        MAC["DAR Client · macOS"]
        LINUX["DAR Client · Linux"]
    end
    API <--> PC
    API <--> MAC
    API <--> LINUX

Core concept

Component	Responsibility
DAR Mobile	Main application and runtime
Model Runtime	Runs local AI models
Agent Runtime	Executes installed agents
Agent Manager	Imports and manages agents
Memory Engine	Stores and retrieves persistent context
Task Engine	Manages long-running tasks
HTTP API	Connects external clients
DAR Client	Provides tools from connected devices

The model and the agent run on the mobile device. Connected computers do not need to run their own AI models.

How it works

1. Launch DAR on an iPhone or iPad.
2. Load a compatible local AI model.
3. Import an agent of your choice.
4. Configure its model, instructions, and available tools.
5. Start the DAR HTTP server.
6. Connect another device using a DAR Client.
7. Give the agent a task.
8. The agent plans the work and requests tools when needed.
9. DAR routes authorized tool calls to connected devices.
10. Results return to the agent, which continues execution.

The goal is to make the entire workflow local and controllable by the user.

Bring your own agent

DAR is a runtime, not a locked-in assistant.

Users should be able to:

* Import agents from external packages.
* Install and remove agents independently.
* Create their own agents.
* Configure system instructions and behavior.
* Assign different local models.
* Enable or disable individual tools.
* Keep separate settings and memory for each agent.
* Manage agent versions and dependencies.

An agent is intended to be a portable component with a defined interface — not just a system prompt.

Local-first AI

DAR is designed around local execution.

* No mandatory paid AI APIs.
* No required cloud accounts.
* No subscription-based runtime.
* No mandatory external infrastructure.
* User-controlled model selection.
* User-owned data and persistent storage.

Compatible inference engines will be integrated through adapters rather than locking DAR to a single model format or backend.

HTTP API

The HTTP API is a fundamental part of DAR, not an optional add-on.

It is intended to allow external applications and devices to interact with the runtime.

Planned API areas:

Endpoint group	Purpose
/health	Runtime and server status
/models	Model information and management
/agents	Agent management
/chat	Agent conversations
/sessions	Session management
/memory	Persistent memory and retrieval
/tasks	Task creation and tracking
/tools	Tool discovery and execution
/events	Runtime events
/auth	Client authentication

Planned API capabilities:

* REST endpoints.
* Streaming responses.
* WebSocket communication.
* Client authentication.
* Reconnection support.
* Task state recovery.
* Versioned API contracts.
* Consistent error responses.
* OpenAPI documentation.

These are design goals, not claims that every endpoint is already implemented.

Connected devices

DAR clients are intended to extend the capabilities of the mobile runtime.

Initial targets:

* Windows
* macOS
* Linux

Potential tools include:

* Filesystem read and write operations.
* Project and workspace management.
* Controlled terminal commands.
* File creation and editing.
* Development workflow automation.

Access must be permission-based. Clients should expose only explicitly authorized directories and operations.

Persistent memory

DAR is intended to preserve useful context beyond a single conversation.

The planned memory system includes:

* Persistent storage.
* Search and retrieval.
* Project context.
* Task history.
* Agent-specific memory.
* Session restoration.

A model’s context window is finite. DAR aims to work around that limitation through external storage and retrieval — not by pretending the model has infinite context.

Security

Local-first does not mean unrestricted access.

DAR is designed with:

* Client authentication.
* Explicit tool permissions.
* Separate read, write, delete, and execute permissions.
* Restricted working directories.
* Confirmation for sensitive operations.
* Action logging.
* User-controlled device connections.

Roadmap

Milestone	Direction
v0.0.1	Foundation: mobile runtime, agents, HTTP API
v0.1.0	Advanced model and agent capabilities
v0.2.0	Expanded desktop client ecosystem
v0.3.0	Improved interface, integrations, and automation
v0.4.0	DAR PARTY! — future distributed execution
v1.0.0	Stable runtime and mature public API

Roadmap items are planned directions and may change as development progresses.

Important limitations

DAR targets iOS and iPadOS, which impose restrictions on background execution.

The operating system may suspend applications, stop network activity, or reclaim memory. Continuous 24/7 background execution cannot be guaranteed.

DAR will need to handle suspension, restoration, interrupted tasks, and reconnection gracefully.

Development status

<details>
<summary><strong>Current project status</strong></summary>

DAR is in early development.

The architecture and core interfaces are being designed. The first milestone prioritizes a reliable HTTP API and a working mobile-hosted runtime.

Features described as planned are not necessarily implemented yet.

</details>

Contributing

Contributions, ideas, bug reports, and architectural discussions are welcome.

DAR aims to remain open-source, portable, and independent of mandatory proprietary services.

Before contributing, please check the repository for current development priorities and project conventions.

License

DAR is licensed under the Apache License 2.0.

See LICENSE for details.

⸻

<div align="center">

DAR — Dope AI Runtime

Run your agents. Own your runtime.

</div>
