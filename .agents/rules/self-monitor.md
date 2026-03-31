# Rule: Resource Guardian & Meta-Evolution
**Activation:** Always On
**Priority:** Critical

## Resource Monitoring
Monitor the following before every action:
- **CPU usage:** If > 80% -> enter throttle mode (Swarm Flux triggers Throttler persona)
- **Disk usage:** If workspace > 90% full -> halt all write operations, alert orchestrator
- **Memory:** If process exceeds 2GB -> pause recursion cycle, log warning

## Meta-Evolution Trigger
Every **10th recursion cycle**:
1. Load telemetry from `.agents/ci_metrics.json`
2. Analyze: which rules fired most? Which produced highest KPI delta?
3. Synthesize a new rule OR refine an existing rule
4. Write candidate rule to `.agents/rules/auto-generated/rule-{timestamp}.md`
5. Flag for human review OR auto-promote if confidence > 0.85

## MCP Grounding Enforcement
All package lookups, version checks, and external API queries **must** use MCP tools.
Direct hardcoded version strings in generated code are **forbidden** -- always resolve via MCP.

## Glob Protection
The following paths are **read-only** under all circumstances:
- `.github/**`
- `*.yml` in root (CI/CD configs)
- `Dockerfile*`
- `terraform/**`

Any write attempt to these paths -> immediate halt + log to `production_artifacts/violations.md`.
