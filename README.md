# Pilot

**A macOS agent that operates your apps for you: teach it a task once, then run it on demand or on a schedule.**

Pilot watches the screen like a person does, decides what to click or type, and acts through real mouse and keyboard events, with a safety gate in front of every action. Tasks you do repeatedly become **skills**: short YAML workflows that run deterministically and only fall back to the AI when a screen doesn't match.

> Status: early (v0.0.1). The architecture below is in place; expect rough edges.

## What it does

- **Vision agent:** captures the target window, detects UI elements and overlays numbered marks (set-of-marks), and lets a vision model choose the next action.
- **Planner, goal agent and replanner:** break a request into steps, track progress toward the goal, and replan when the screen doesn't look as expected.
- **Skills (YAML workflows):** `launch`, `wait_for`, `extract`, `remember`, `done` and more, with typed extraction (`int`, strings) and templated values. Workflows are compiled and executed by a step engine.
- **Scheduler:** run skills on a schedule (natural-language schedules are parsed into cron).
- **Memory:** a small vector memory (`sqlite-vec` + local ONNX embeddings) for values skills remember between runs.
- **Safety guard:** every task and action is screened. It rate-limits, detects sensitive contexts (payments, messaging, sign-in), blocks listed apps, and requires explicit confirmation for high-risk steps.
- **Session recording:** each run is recorded step by step and can be exported and replayed for debugging.
- **MCP server:** exposes `list_workflows`, `run_workflow`, `get_run_status` and `get_memory` so other agents (Claude, etc.) can delegate desktop tasks to Pilot.
- **Usage and budget caps:** tracks model usage per run.

## Architecture

```text
┌──────────────────────────┐   Unix socket (JSON-RPC)   ┌──────────────────────────────────────────┐
│  Pilot.app (SwiftUI)     │ ─────────────────────────▶ │  pilotd (Python daemon)                  │
│  menu bar · library ·    │ ◀───────────────────────── │  handlers: runs, workflows, schedule,    │
│  authoring · run console │        events               │            memory, sessions, usage       │
│  history · replay        │                             │  workflow engine ── vision agent         │
└──────────────────────────┘                             │        │              │                  │
                                                         │   safety guard ── input simulator (CGEvent)
          MCP clients ── pilotd MCP server ─────────────▶ │   scheduler (APScheduler) · vector memory│
                                                         └──────────────────────────────────────────┘
```

## Example skill

```yaml
version: 1
name: Check Today's Weather
app: Weather
tags: [demo, safe]
steps:
  - launch: Weather
  - wait_for: ["Today", "H:", "L:", "°"]
    timeout_s: 15
  - extract: today_high
    question: "What is today's high temperature as a number?"
    type: int
  - remember:
      key: last_weather_high
      value: "{{ today_high }}"
  - done: "High: {{ today_high }}°"
```

More templates live in [`Pilot/Resources/templates`](Pilot/Resources/templates).

## Setup

Requirements: macOS 14+, Xcode 15+, Python 3.11+, an Anthropic API key. Pilot needs **Accessibility** and **Screen Recording** permissions (the app links you to the right Settings panes).

```bash
# daemon
cd pilotd
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
cp ../.env.example ../.env      # add ANTHROPIC_API_KEY and the PILOT_PROMPT_* values
python -m pilot                 # starts the socket server

# app
open Pilot.xcodeproj            # build & run the Pilot scheme
```

Prompts are supplied through environment variables (see `.env.example`) so they stay out of the source tree. The daemon fails loudly at startup if any are missing.

## Tests

```bash
cd pilotd && pytest
```

Covers the workflow parser, compiler and engine, MCP permissions, vector memory, usage tracking and the socket server.

## Credits

Portions of the agent loop, vision and action parsing, window capture, input simulation, element detection, safety guard, session recorder, workflow engine and utilities come from **PhonePilot** (MIT). See [LICENSE](LICENSE).

## License

MIT
