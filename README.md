# EcoJarvis

A lightweight, open-source personal AI assistant ("Jarvis-style") designed around **computational and economic sustainability**.

## Why EcoJarvis?

Most open-source personal assistants either demand high-end hardware and always-on cloud servers, or waste API tokens by sending every routine request to large frontier models.

EcoJarvis takes a different approach:
* **Low-Spec Friendly:** Runs smoothly on modest hardware without requiring dedicated GPUs or heavy background services.
* **Smart Hybrid Routing:** Handles simple commands, local automations, and file operations locally; invokes Claude only when complex reasoning is genuinely needed.
* **Token & Context Efficiency:** Uses aggressive local caching and lean context windows to keep API costs minimal and predictable.
* **Privacy-First:** Configuration, logs, and personal memory stay local by default.

## Planned Architecture

```text
[ User Input (CLI / Voice / Chat) ]
                 │
                 ▼
      [ Local Intent Router ] ──► Routine Task? ──► [ Local Skills / OS Scripts ]
                 │
           Complex Task?
                 │
                 ▼
     [ Context Optimizer & Cache ]
                 │
                 ▼
          [ Claude API ]
