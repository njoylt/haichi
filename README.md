# HAICHI

**Self-hosted local multi-agent workspace for Windows & Linux.**

HAICHI coordinates local Ollama models and optional cloud AI providers through one browser dashboard on `localhost`. It is designed for software engineers and privacy-conscious developers who want local AI agents to review code, verify hypotheses, scan diffs for secrets, execute sequential pipelines, and retain workflow history—with zero cloud telemetry and zero monthly SaaS subscriptions.

[![Website](https://img.shields.io/badge/Website-haichi.app-blue)](https://haichi.app)
[![Release](https://img.shields.io/badge/Release-v1.2.0-green)](https://github.com/njoylt/haichi/releases/tag/v1.2.0)
[![Tests](https://img.shields.io/badge/Tests-250%20passing-brightgreen)](https://haichi.app)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey)](https://haichi.app)

![HAICHI oversight dashboard](assets/overview.png)

## What's New in v1.2.0

- 🔄 **The Reviewer → Verifier Loop**: An adversarial dual-model loop where Agent A (Reviewer) spots potential bugs and Agent B (Verifier) attempts to disprove or validate them. Only evidence-backed fixes survive.
- 🛡️ **Git & Pre-Commit Secret Scanner**: Audits uncommitted workspace diffs against API tokens and credentials (OpenAI, Hugging Face, GitHub, AWS), auto-redacts sensitive tokens, and drafts conventional commit messages.
- ⚡ **Sequential VRAM Scheduler**: Prevents Out-Of-Memory GPU crashes when orchestrating multiple models on consumer hardware by executing tasks sequentially with state persistence.
- 🧪 **Code Sandbox & Auto-Heal**: Runs generated code in an isolated execution sandbox, detecting exceptions and automatically rolling back via `.haichi.bak` snapshots if a run fails.
- 🐧 **Linux Standalone Support**: Native pre-packaged distributions for both Windows 10/11 x64 and Linux x64 (Ubuntu, Debian, Arch, Fedora).
- ✅ **250 Verified Local Tests**: Comprehensive end-to-end test suite passing across all routes, migrations, and edition limits.

## Core Capabilities

- **Local Discovery**: Detects installed Ollama models and hardware parameters to recommend safe model configurations.
- **Configurable Agents**: Configure custom system prompts, temperatures, and model assignments per agent.
- **Workflow Persistence**: Complete plan and discussion history stored locally in SQLite (`haichi.db`).
- **Zero Cloud Leakage**: Personal edition binds strictly to loopback (`127.0.0.1`) with zero external telemetry.
- **Cloud Provider Extensibility (Pro)**: Optional integration with OpenAI, Anthropic Claude, Google Gemini, and GitHub Models when additional capability is required.

## Product Screens

| Models & VRAM | Agents Configuration |
|---|---|
| ![Local model discovery](assets/models.png) | ![Agent configuration](assets/agents.png) |

| Multi-Agent Collaboration | Settings & Security |
|---|---|
| ![Completed multi-agent discussion](assets/discussion.png) | ![Provider settings](assets/settings.png) |

## Editions

| Feature | Personal (Free) | Developer Pro |
|---|:---:|:---:|
| Local Ollama models | ✅ Yes | ✅ Yes |
| Maximum agents | 2 | Hardware-limited |
| Active workflows | 1 | Hardware-limited |
| Git & Secret Scanner | ✅ Yes | ✅ Yes |
| Reviewer → Verifier Loop | ✅ Yes | ✅ Yes |
| Code Sandbox Auto-Heal | ✅ Yes | ✅ Yes |
| Windows & Linux Binaries | ✅ Yes | ✅ Yes |
| Cloud AI Providers | ❌ No | Optional (OpenAI, Claude, Gemini) |
| Tailscale Remote Access | ❌ No | ✅ Yes |
| License | Personal non-commercial | Commercial use (perpetual v1.x) |
| Price | **FREE (0.00 €)** | **29 €** *(14.50 € with LAUNCH50)* |

*Developer Pro is a one-time payment for perpetual use of Version 1.x. No monthly subscriptions.*

## Getting Started

### 1. Download Pre-Packaged Binary
Download the latest standalone package directly from [GitHub Releases](https://github.com/njoylt/haichi/releases/tag/v1.2.0) or from [haichi.app](https://haichi.app):
- **Windows**: Download `HAICHI-v1.2.0-Personal-windows-x64.zip`, extract, and double-click `run_local.bat`.
- **Linux**: Download `HAICHI-v1.2.0-Personal-linux-x64.tar.gz`, extract (`tar -xzf ...`), and run `./run_local.sh`.

### 2. Prerequisites
- **Ollama**: Ensure Ollama is running locally (`ollama serve`). Recommended models: `qwen2.5-coder:7b`, `llama3.1:8b`, or `gemma2:2b`.
- HAICHI automatically discovers your installed models upon launch on `http://127.0.0.1:18080`.

## Repository Scope

This repository contains public product information, releases, and documentation. Commercial license packages and full source code are distributed under the HAICHI End-User License Agreement via [haichi.app](https://haichi.app).
