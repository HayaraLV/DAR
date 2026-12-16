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

</div>

## ✦ What is DAR?

**DAR (Dope AI Runtime)** is an open-source platform for running autonomous AI agents using locally hosted models.

DAR turns an iPhone or iPad into the central runtime of an AI environment.

Your mobile device runs the model, manages agents, maintains persistent memory and orchestrates tasks. Other computers connect over your local network and expose their capabilities to the runtime.

The result is a distributed-by-design architecture with a mobile AI core and connected desktop execution environments.

### The idea

| Traditional AI setup | DAR |
|:--|:--|
| Cloud-hosted intelligence | Local model execution |
| Platform-controlled agents | User-installed agents |
| External infrastructure | User-owned runtime |
| Limited device integration | Connected computer tools |
| Provider-dependent workflows | Open API and extensibility |

---

## ✦ Architecture

<div align="center">

**ONE MOBILE CORE. MULTIPLE CONNECTED MACHINES.**

</div>

```mermaid
flowchart TB
    subgraph DAR["DAR CORE — iPhone / iPad"]
        APP["DAR Application"]
        MM["Model Manager"]
        MODEL["Local AI Model"]
        AM["Agent Manager"]
        AR["Agent Runtime"]
        MEM[("Persistent Memory")]
        TASK["Task & Session Engine"]
        API["HTTP / WebSocket API"]

        APP --> MM
        MM --> MODEL
        APP --> AM
        AM --> AR
        AR <--> MODEL
        AR <--> MEM
        AR <--> TASK
        AR <--> API
    end

    subgraph LAN["LOCAL NETWORK"]
        PC1["Windows Client"]
        PC2["macOS Client"]
        PC3["Linux Client"]
    end

    API <--> PC1
    API <--> PC2
    API <--> PC3

    PC1 --> TOOLS1["Filesystem / Terminal / Projects"]
    PC2 --> TOOLS2["Filesystem / Terminal / Projects"]
    PC3 --> TOOLS3["Filesystem / Terminal / Projects"]
### Runtime flow

1. Load a local model on your mobile device.
2. Import an agent into DAR.
3. Configure its model, instructions and available tools.
4. Start the local DAR server.
5. Connect desktop clients over LAN.
6. Submit a task.
7. The agent reasons and requests authorized operations.
8. Connected computers execute those operations.
9. Results return to the agent.
10. Memory and task state are preserved.

---

<div align="center">

  <sub>DESIGNED FOR LOCAL AI. BUILT FOR USER CONTROL.</sub>

</div>

---
