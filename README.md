# Dare Timileyin

**Backend & AI Infrastructure Engineer** · Go, Python, TypeScript · Distributed Systems, AI Agents & Edge Computing

I build the infrastructure AI agents run on: model routing, tool execution, and the link between software and physical devices.

Currently building **[Nexalware AgentOS](https://github.com/nexalware/agentos)**, an open-source operating system for AI agents, and **[Nexalware](https://nexalware.com/)**, a platform that lets software and AI agents control physical devices.

## Nexalware AgentOS

Build AI agents in a few lines of code, with any model, on your own machine. Open source under Apache 2.0, in active development.

- **A Go engine built like a kernel:** features are modules, and extensions are drivers: separate programs in any language that the engine starts, health-checks and restarts, so a crashing extension never takes the engine down
- **Model routing:** OpenAI, Anthropic, Groq, Ollama and any OpenAI-compatible server, with quality tiers, automatic fallback, circuit breakers, rate-limit pauses, streaming and voice
- **A public gRPC protocol with guarantees:** breaking changes fail CI, and a conformance suite proves every SDK behaves the same
- **Secure by default:** keys stay in the environment, drivers receive only the secrets they list, and nothing downloads unless you ask
- **Embeddable:** run the engine inside any Go program, or as a local service behind the Python SDK
- **Designed in the open:** each major decision is written up as a design record, from the kernel and drivers to agents, tools and durable workflows

`Go` `gRPC` `Protocol Buffers` `Python` · **Today:** engine, driver kit and Python SDK · **Next:** agents with tools and memory, durable workflows, TypeScript and Go SDKs

## Nexalware

Offline-first AIoT platform that lets software and AI agents securely control and coordinate physical devices.

- **Platform:** microservices for authentication, devices, scheduling, rule engine, notifications, webhooks and admin, connected over MQTT, gRPC and PostgreSQL
- **AI agents:** MCP servers in TypeScript and Python, so AI agents can discover devices and act on real hardware
- **Edge:** ESP32 devices with per-device MQTT authentication that keep working when the network drops

| Project | Description | Package |
| --- | --- | --- |
| [nexalware-node](https://github.com/nexalware/nexalware-node) | TypeScript SDK for the Nexalware API | [@nexalware/sdk](https://www.npmjs.com/package/@nexalware/sdk) |
| [nexalware-python](https://github.com/nexalware/nexalware-python) | Python SDK for the Nexalware API | PyPI |
| [nexalware-mcp-node](https://github.com/nexalware/nexalware-mcp-node) | MCP server that lets AI agents control devices | [@nexalware/mcp](https://www.npmjs.com/package/@nexalware/mcp) |
| [nexalware-mcp-python](https://github.com/nexalware/nexalware-mcp-python) | Python MCP server for Nexalware | PyPI |
| [docs](https://github.com/nexalware/docs) | Developer documentation and API reference | |

## Other projects

**[Distributed Device Control System](https://github.com/Darrey1/distributed-device-control-system/)**: Go and gRPC service for device registration, telemetry, acknowledged command dispatch and state synchronisation across gateways.

**[Nexalware Smart Socket](https://github.com/Darrey1/IOT-BASED-SMART-SOCKET-FOR-REMOTE-APPLIANCE-MANAGEMENT)**: ESP32 smart socket with per-device MQTT authentication. Schedules run on the device against an onboard clock, so it keeps working with no network.

**[Remote MCP Server](REPO_URL)**: MCP server exposing live market data as tools for AI clients, with session lifecycle, tool discovery and streaming responses.

**[Smart Water Pump Controller](https://github.com/Darrey1/IOT-BASED-SMART-W-ATER-PUMP-CONTROLLER)**: Arduino tank controller with automatic pump switching and two-way SMS control over GSM.

## Technologies

`Go` `Python` `TypeScript` `gRPC` `Protocol Buffers` `Fastify` `FastAPI` `PostgreSQL` `MongoDB` `Redis` `Docker` `MQTT` `MCP` `C++`

## Background

- About 5 years building production backends across crypto payments, P2P trading, real estate AI, Web3 and IoT device infrastructure
- Founder of Nexalware
- Top Rated on Upwork with a 100% Job Success Score
- B.Eng. Telecommunications Engineering, Federal University of Technology, Minna

Open to roles and collaborations in AI infrastructure, distributed systems and developer tools.

---

[AgentOS](https://github.com/nexalware/agentos) · [Website](https://nexalware.com/) · [GitHub Org](https://github.com/nexalware) · [LinkedIn](https://www.linkedin.com/in/dare-timileyin-b2099a241/) · [X](https://x.com/daretimileyin42) · daretimileyin1@gmail.com
