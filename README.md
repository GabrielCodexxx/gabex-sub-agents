# Gabex Sub-Agents

> Turn your coding sessions into a multi-agent orchestrator. Delegate heavy, parallelized, token-intensive, and multi-runtime tasks to sub-agents in the background while you keep building.

![Orchestrator](https://img.shields.io/badge/Orchestrator-orange)
![Sub-agents](https://img.shields.io/badge/Sub--agents-black)
![Gabex Skill](https://img.shields.io/badge/Gabex_Skill-grey)
![Gabex-orchestrator](https://img.shields.io/badge/gabex--orchestrator-black)
![Platform](https://img.shields.io/badge/Windows_|_macOS_|_Linux-grey)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Contents
- [Why Use This](#why-use-this)
- [How It Works](#how-it-works)
- [Installation](#installation)
- [Usage](#usage)
- [Concurrency & Safety Model](#concurrency--safety-model)
- [Author](#author)
- [License](#license)

---

## Why Use This
* **Context & Token Savings**: Move full-repo audits, large refactors, and research sweeps to independent background workers instead of burning through your primary assistant's context window.
* **Multi-Target Parallelism**: Fan out multiple sub-agents concurrently (e.g. testing, profiling, refactoring) to complete complex engineering milestones in parallel.
* **Genuinely Independent Reviews**: Bring in a fresh, independent sub-agent instance to review your current implementation or run regression testing.

| Solo Coding Session | With Gabex Orchestrator |
| :--- | :--- |
| **Heavy Audits / Refactors** | Runs inline, consuming your primary context | Handed off to an isolated background sub-agent |
| **Second Opinions** | Same model, same session history | Independent model audits the implementation |
| **Parallel Throughput** | Blocked on executing one task at a time | Multiple jobs run while you stay responsive |
| **Verification** | Manual inspection and review | Automated validation checks, typechecks, and builds |

---

## How It Works

```mermaid
graph LR
    Orchestrator["Gabex Orchestrator"] -->|"writes brief"| Dispatch["Sub-Agent Task"]
    Orchestrator -->|"keeps building your task"| Orchestrator
    
    Dispatch -->|"launched in background"| Decision{"Job Type"}
    
    Decision -->|"read-only"| Sandbox["Sandbox Mode (runs concurrently)"]
    Decision -->|"writes files"| Worktree["Isolated Workspace / Branch"]
    
    Sandbox --> Result["Result Log / Output"]
    Worktree --> Result
    
    Result -->|"verification / review"| Verify["Verify Changes"]
    Verify -->|"approved"| Merge["Folded into Main Branch"]
```

1. **Brief & Dispatch**: The orchestrator writes a self-contained prompt brief, dispatches the task to a background sub-agent, and instantly hands control back to the user to maintain development flow.
2. **Execution**: The sub-agent processes the task inside an isolated workspace (e.g. Git worktree) or a read-only sandbox.
3. **Verification**: When complete, the orchestrator inspects the output, verifies changes, and requests your approval before folding them into the main codebase.

---

## Installation

### Workspace-level Use (Default)
Simply clone this repository and open the workspace. Your agent will automatically discover and load the custom skill configuration from `.agents/`:
```bash
git clone https://github.com/GabrielCodexxx/gabex-sub-agents.git
cd gabex-sub-agents
```

### Global Customization Use
To make the `gabex-orchestrator` skill available globally across all projects on your machine, copy the skill folder to your global config directory:

* **Windows**:
  ```powershell
  Copy-Item -Recurse .agents\skills\gabex-orchestrator "$env:USERPROFILE\.gemini\config\skills\"
  ```
* **macOS / Linux**:
  ```bash
  cp -r .agents/skills/gabex-orchestrator ~/.gemini/config/skills/
  ```

---

## Usage
Simply invoke the orchestrator skill in your chat prompt. For example:

* *"Have a Gabex sub-agent review my current changes for bugs while we build out the login logic."*
* *"Spin up a speed-demon sub-agent to profile the database parser and write micro-benchmarks."*
* *"Get a second opinion from Gemini on this caching architecture while I continue writing the main controller."*

---

## Concurrency & Safety Model
To prevent files from being modified concurrently by both you and the sub-agent, the orchestrator enforces strict isolation rules:

| Job Type | Writes Files? | Isolation Level | Concurrent with Session? |
| :--- | :---: | :--- | :--- |
| **Code Review / Audits** | No | Read-only Sandbox | **Yes** |
| **Architecture Analysis** | No | Read-only Sandbox | **Yes** |
| **Research Sweeps** | No | Read-only Sandbox | **Yes** |
| **Feature Implementations** | Yes | Isolated Workspace | **Yes** (on separate files) |
| **Monolithic Refactoring** | Yes | Isolated Workspace | **Yes** (on separate files) |

---

## Author
Created and maintained by **Gabriel Martinez Portillo**.

## License
Released under the [MIT License](LICENSE).
