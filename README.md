# Gabex Sub-Agents

> Turn your coding sessions into a multi-agent orchestrator. Delegate heavy, parallelized, token-intensive, and multi-runtime tasks to Google Antigravity (`agy`) sub-agents in the background while you keep building.

---

## What is this?
A workspace-level custom skill (**`gabex-orchestrator`**) stored in your customizations folder (`.agents/skills/gabex-orchestrator/SKILL.md`). When this skill is loaded, your AI coding assistant ceases to operate as an isolated worker and acts instead as a **Principal AI Engineer and Orchestrator**. 

It writes self-contained task briefs, provisions isolated git worktrees, launches background `agy` sub-agents, continues interacting with you on primary feature work, and later collects, verifies, and folds in the completed results.

---

## Why Use This?
* **Context & Token Savings**: Move full-repo audits, large refactors, and research sweeps to independent background workers instead of burning through your primary assistant's context window.
* **Multi-Target Parallelism**: Fan out multiple sub-agents concurrently (e.g. testing, profiling, refactoring) to complete complex engineering milestones in parallel.
* **Genuinely Independent Reviews**: Bring in a fresh, independent instance of Gemini via Antigravity to review your current implementation or run regression testing.

| Solo Coding Session | With Gabex Orchestrator |
| :--- | :--- |
| **Heavy Audits / Refactors** | Runs inline, consuming your primary context | Handed off to an isolated background sub-agent |
| **Second Opinions** | Same model, same session history | Independent model audits the implementation |
| **Parallel Throughput** | Blocked on executing one task at a time | Multiple jobs run while you stay responsive |
| **Verification** | Manual inspection and review | Automated git diff checks, typechecks, and builds |

---

## How It Works
```
[Primary Session] ──(Briefs & Dispatches)──► [Antigravity Sub-Agent] (Runs in Background)
       │                                              │
       ▼ (Keep Coding Concurrently)                   ▼ (Writes code in isolated worktree)
[User Workspace] ◄──(Merge after verification)────────┘
```
1. **Brief & Dispatch**: The orchestrator writes a self-contained prompt, launches the task non-interactively via the CLI (`agy -p`), and instantly hands control back to the user.
2. **Execution**: The sub-agent processes the task inside an isolated Git worktree or read-only sandbox.
3. **Verification**: When complete, the orchestrator inspects the `git diff`, runs standard linter/build scripts, and requests your approval before merging.

---

## Prerequisites

1. **Install the Google Antigravity CLI**
   * **macOS / Linux**:
     ```bash
     curl -fsSL https://antigravity.google/cli/install.sh | bash
     ```
   * **Windows (PowerShell)**:
     ```powershell
     irm https://antigravity.google/cli/install.ps1 | iex
     ```
   * *See the [Official Guide](https://antigravity.google/docs/cli/getting-started) for details.*

2. **Authenticate Google Account**
   Run `agy` once in your terminal to complete the one-time Google OAuth browser verification flow:
   ```bash
   agy
   ```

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
| **Feature Implementations** | Yes | Isolated Git Worktree | **Yes** (on separate files) |
| **Monolithic Refactoring** | Yes | Separate Git Worktree | **Yes** (on separate files) |

---

## Author
Created and maintained by **Gabriel Martinez Portillo**.

## License
Released under the [MIT License](LICENSE).
