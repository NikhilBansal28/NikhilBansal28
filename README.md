# Hi, I'm Nikhil Bansal

**Software Engineer building Generative AI and agentic systems: multi-agent workflows, voice AI agents, LLM tooling, and the backend services behind them.**

[![Portfolio](https://img.shields.io/badge/Portfolio-AI%20Engineer-4338ca?style=flat-square)](https://nikhilbansal28.github.io/AI-Engineer-Portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nikhilbansal28-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nikhilbansal28/)
[![Email](https://img.shields.io/badge/Email-er.nikhilbansal21%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:er.nikhilbansal21@gmail.com)

I design and ship LLM-powered software end to end: agent graphs that plan and use tools, guardrails that keep their output grounded in evidence, evaluation suites that measure whether they actually work, and the APIs and data stores that run them in production.

## What I build

- **Agentic AI systems** — multi-agent workflows with LangGraph, where agents plan, call tools, and check each other's work
- **Voice AI agents** — real-time streaming pipelines with Pipecat and WebRTC: speech to text, tool-calling LLM, and text to speech, with interruptions handled
- **LLM tooling** — tool servers over the Model Context Protocol (MCP), human-approval steps, and resumable runs
- **Guardrails and evaluations** — evidence checks that reject unsupported output, and benchmarks that score agents against a non-LLM baseline
- **Backend services** — REST APIs with FastAPI, PostgreSQL and Redis, packaged with Docker
- **Model flexibility** — the same agent running on Gemini, Groq, or a local model through Ollama

## Featured projects

### [Sherlog: Agentic Incident Investigator](https://github.com/NikhilBansal28/Sherlog-Agentic-Incident-Investigator)

An AI incident investigator for containerised applications. Describe the problem in plain words, and a team of agents investigates the real, running Docker containers, names the one where the problem starts, shows the evidence, and proposes a fix.

- A lead agent proposes competing hypotheses, investigators test them in parallel, and a reviewer tries to disprove the report
- Read-only tools over MCP: logs, container state, resource usage, and Prometheus metrics
- Evidence guardrails reject any report that blames a container nobody inspected
- Nothing is changed without human approval
- **Measured:** 7/7 injected faults traced to the right container, 11/11 adversarial cases passed, and 92% root-cause accuracy against 42% for a non-LLM baseline

`Python` `LangGraph` `LangChain` `MCP` `FastAPI` `Docker` `Prometheus`

### [Deskbell: Streaming Voice AI Agent](https://github.com/NikhilBansal28/Deskbell-Streaming-Voice-AI-Agent)

A voice AI front desk for clinics. A patient calls from the browser and talks the way they would on the phone, and an AI receptionist answers questions and books, moves, and cancels appointments in a real appointment book. The clinic gets a dashboard of every call and who needs ringing back.

- Low-delay, two-way audio over WebRTC, with turn detection so the caller can interrupt mid-sentence
- A streaming pipeline built on Pipecat: Whisper on Groq for speech to text, Gemini for reasoning and tool calls, and Piper running locally for the voice
- Eight tools that enforce the clinic's rules in code, so the model never states a slot or a booking it did not get from a tool
- A dashboard with masked transcripts, a call-back list, and each reply's delay broken down by step
- **Measured in development testing:** 8 of 9 test calls that asked for a slot ended in a booking, a median of 0.09 s to first audio from text to speech, and 31 automated tests

`Python` `Pipecat` `WebRTC` `Gemini` `Whisper` `Piper` `FastAPI` `SQLite`

## More projects

| Project | What it is | Stack |
|---|---|---|
| [**InvoicePro**](https://github.com/NikhilBansal28/InvoicePro-By-NikhilBansal) | GST invoicing app in the browser with exact tax maths, GSTIN validation, and PDF export; 130 unit and 18 end-to-end tests | JavaScript, HTML, CSS, Playwright |
| [**Real-Time Location Tracker**](https://github.com/NikhilBansal28/RealTime-Tracker-Using-NodeJs) | Live device locations on a shared map, streamed over WebSockets | Node.js, Express, Socket.IO, Leaflet |
| [**Employee Performance Evaluation System**](https://github.com/NikhilBansal28/Employee-Management-System) | Desktop HR application with employee records and 360-degree feedback | Java, Swing, MySQL |
| [**Hotel Management System**](https://github.com/NikhilBansal28/Hotel-Management-System) | Front-desk desktop app for guests, rooms, bookings, and billing | Python, Tkinter, MySQL |

## Tech stack

**Generative AI:** LangGraph · LangChain · Model Context Protocol (MCP) · Multi-Agent Systems · Voice Agents (Pipecat) · Speech to Text (Whisper) · Text to Speech (Piper) · Tool Calling · Prompt Engineering · LLM Evaluation · Guardrails

**Models:** Gemini · Groq · Ollama (local models)

**Languages:** Python · Java · JavaScript · SQL

**Backend:** FastAPI · REST APIs · Node.js · Express · WebSockets · WebRTC

**Data and tools:** PostgreSQL · MySQL · Redis · Docker · Git · GitHub Actions · Azure DevOps · Postman

**Certifications:** Microsoft Certified: Azure AI Engineer Associate · Microsoft Certified: Azure AI Fundamentals

## Get in touch

I'm open to remote Generative AI and software engineering work. The fastest way to reach me is [email](mailto:er.nikhilbansal21@gmail.com), or connect on [LinkedIn](https://www.linkedin.com/in/nikhilbansal28/).
