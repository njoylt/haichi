# HAICHI

**Self-hosted multi-agent orchestration for Windows.**

HAICHI coordinates local Ollama models and optional cloud AI providers through one browser dashboard. It is designed for developers who want agents to plan, discuss, execute sequential pipelines, and retain local workflow history without moving the orchestration layer to a public SaaS service.

[Product website](https://haichi.app)

![HAICHI oversight dashboard](assets/overview.png)

## What It Does

- Discovers installed Ollama models and recommends practical choices for the workstation.
- Runs multiple configurable agents with stable IDs, editable names, prompts, and model assignments.
- Supports plans, multi-agent discussions, sequential pipelines, retry, and cancellation.
- Persists workflow state and events in local SQLite storage.
- Supports optional OpenAI, Anthropic, Google Gemini, and GitHub Models credentials in Pro.
- Provides localhost-first operation and optional password-protected Tailscale access in Pro.
- Includes dark, light, amber, forest, and mono interface themes.

## Product Screens

| Models | Agents |
|---|---|
| ![Local model discovery](assets/models.png) | ![Agent configuration](assets/agents.png) |

| Multi-agent result | Provider settings |
|---|---|
| ![Completed multi-agent discussion](assets/discussion.png) | ![Provider settings](assets/settings.png) |

## Editions

| Feature | Personal | Developer Pro |
|---|---:|---:|
| Local Ollama models | Yes | Yes |
| Maximum agents | 2 | Hardware-limited |
| Active workflows | 1 | Hardware-limited |
| Cloud providers | No | Optional |
| Tailscale remote access | No | Yes |
| License | Personal, non-commercial | Commercial use by one individual |
| Price | Free | EUR 49 one-time |

Developer Pro grants perpetual use of Version 1.x. Future major versions may be sold separately. Cloud provider usage is billed independently by the selected provider.

## Requirements

- Windows 10 or Windows 11
- Ollama for local model execution
- A suitable local model; HAICHI can recommend one based on detected hardware
- Provider API credentials only when optional cloud models are used

## Delivery

HAICHI is distributed as a standardized Windows ZIP package. Customers extract the archive and launch the included local runner. The product does not include custom development, consulting, 1:1 services, or individually customized fulfillment.

## Support

Documentation and public issue tracking are provided on an as-available basis. Technical support, response times, maintenance, and service-level agreements are not guaranteed.

## Repository Scope

This repository contains public product information and screenshots only. HAICHI source code and commercial release packages are not distributed from this repository.

## License

HAICHI is proprietary software. See [LICENSE.md](LICENSE.md) for the scope of this public repository. Software purchases are governed by the HAICHI End-User License Agreement supplied with the product.
