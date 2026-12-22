# Project Negro Stark

**A local-first, self-hosted AI assistant for everyday life, smart homes and homelabs.**

> Status: early-stage planning and development. The architecture and features described below are proposed; there is no production release or verified adoption data yet.

## Vision

Advanced personal assistants should be accessible without mandatory paid subscriptions or cloud APIs. Negro Stark aims to combine local AI, voice interaction, home automation, personal productivity and infrastructure monitoring into a modular, privacy-oriented platform that can run on repurposed consumer hardware.

The project also serves as a practical learning environment for Linux, networking, containers, cloud architecture and AI engineering.

## Planned capabilities

- Local language models and conversational assistant with configurable personality.
- Voice activation, speech recognition and speech synthesis.
- Home Assistant integration for smart devices and routines.
- Workflow automation, reminders, study support and optional LifeOS integration.
- Homelab dashboards, health checks and infrastructure monitoring.
- Mobile-friendly interface and protected remote access.

## Proposed architecture

```mermaid
flowchart TD
    U[Voice or mobile interface] --> A[Assistant API - FastAPI]
    A --> L[Local LLM - Ollama]
    A --> M[Memory - PostgreSQL]
    A --> P[Permission and confirmation layer]
    P --> H[Home Assistant]
    P --> W[n8n workflows]
    P --> I[Homelab integrations]
    I --> G[Prometheus and Grafana]
```

| Layer | Candidate technologies |
| --- | --- |
| Host | Ubuntu, Docker Compose |
| Local intelligence | Ollama, small quantized language models |
| Voice | Whisper or Vosk, Piper, OpenWakeWord |
| Backend and UI | Python, FastAPI, React |
| Memory | PostgreSQL |
| Integrations | Home Assistant, n8n |
| Observability | Prometheus, Grafana |
| Remote access | Tailscale, optional |

Initial target: a repurposed Dell laptop with 16 GB RAM. Actual memory use, latency and model quality will be measured before publishing hardware recommendations. Some optional integrations can have their own terms or costs; core functionality is intended to work without paid AI APIs.

## Roadmap

- [ ] Phase 1 — Set up Linux, container networking, secret management and monitoring.
- [ ] Phase 2 — Build a minimal local text assistant and health endpoint.
- [ ] Phase 3 — Add voice input/output and activation.
- [ ] Phase 4 — Connect Home Assistant with allowlisted, auditable actions.
- [ ] Phase 5 — Add memory, tasks, study workflows and optional LifeOS integration.
- [ ] Phase 6 — Build mobile UI, automated tests and reproducible installation docs.
- [ ] Phase 7 — Benchmark resource use and publish the first tested release.

## Security and privacy principles

- Keep private data local by default; make external integrations opt-in.
- Require explicit confirmation for consequential actions.
- Use scoped service accounts, allowlists and audit logs.
- Never commit credentials, personal data, or real home network configurations.
- Avoid exposing administrative endpoints directly to the internet.

## Getting started

The executable MVP is not published yet. This repository currently documents the project plan. Installation and deployment instructions will be added after the foundation has been tested.

## Contributing

Ideas, architectural feedback and reproducible improvements are welcome. Open an issue describing the problem, proposed solution and relevant environment. Keep contributions focused, avoid exposing secrets and document any security implications.

## License

MIT — see [LICENSE](LICENSE). Third-party tools and models retain their own licenses.

## Maintainer

[Bulgaroni10](https://github.com/Bulgaroni10)

Built around the belief that practical AI and infrastructure knowledge should be accessible to more people.
