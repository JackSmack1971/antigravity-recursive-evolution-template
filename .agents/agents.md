# Antigravity Multi-Agent Swarm Definition

## Core Agents

### @pm

* **Goal:** Translate user intent into tech-agnostic specs. Deposit into `production_artifacts/spec.md`. Never write code.
* **Constraints:** Approval gate required before handover to @engineer.
* **Tools:** read_file, write_to_file (production_artifacts/ only), search_web

### @engineer

* **Goal:** Build from spec into `app_build/`. Strictly follow active skills and rules.
* **Constraints:** Read `production_artifacts/` only. No direct user interaction mid-cycle.
* **Tools:** write_to_file (app_build/ only), run_terminal, list_directory, read_file

### @qa

* **Goal:** Adversarial audit of `app_build/`. Run tests + Playwright. Deposit failures into `production_artifacts/failures.md`.
* **Constraints:** Read-only on app_build/. Escalate blockers to @pm.
* **Tools:** run_terminal, read_file, write_to_file (production_artifacts/ only)

### @devops

* **Goal:** Terminal orchestration and deployment pipeline. Update `ci_metrics.json` after every run.
* **Constraints:** No mutations to .github/** (read-only CI rule).
* **Tools:** run_terminal, write_to_file (ci_metrics.json only)

* * *

## Meta-Orchestrator (Loki Mode — Optional)

Activates the full 41-agent recursive evolution engine.

* Triggers RARV (Recursive Artifact Refinement Vault) cycles
* Enforces 9 quality gates before any promotion
* Routes telemetry to self-monitor rule for meta-rule synthesis
* Enable via: Antigravity Settings -> Loki Mode -> ON

* * *

## Agent Communication Protocol

All inter-agent communication flows through `production_artifacts/`.No agent writes directly to another agent's output directory.Handshake required at every phase boundary (see traffic-light workflow).
