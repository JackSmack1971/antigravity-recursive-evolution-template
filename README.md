# Antigravity Recursive Evolution Template (v3.0)

Zero-human-in-the-loop autonomous swarm that recursively evolves your codebase forever.

## One-Click Setup
1. Clone this repo into your Antigravity workspace root.
2. Copy `settings.json` content into Antigravity → Settings → Agent Manager.
3. Restart Antigravity Agent.
4. (Optional) Enable Loki Mode for the full 41-agent meta-swarm.
5. Create one Artifact → watch the Echo Chamber, Swarm Flux, and Viral Mutation engine take over.

## Features
- Closed-loop KPI refinement (Echo Chamber Skill)
- Dynamic persona switching (Swarm Flux Rule)
- Global cross-project mutation cache (Viral Spread)
- 3-Phase anti-loop workflow (Traffic Light Controller)
- MCP-grounded, resource-guarded, self-evolving meta-rules
- Full Loki Mode compatibility

## Directory Structure
```
antigravity-recursive-evolution-template/
├── README.md
├── .gitignore
├── settings.json                  # copy-paste into Antigravity Settings
├── .agents/
│   ├── agents.md
│   ├── skills/
│   │   └── echo-chamber/
│   │       ├── SKILL.md
│   │       ├── scripts/
│   │       │   ├── run-tests.sh
│   │       │   └── parse-kpis.py
│   │       └── resources/
│   │           └── kpi-schema.json
│   ├── rules/
│   │   ├── swarm-flux.md
│   │   ├── self-monitor.md
│   │   ├── read-only-ci.md
│   │   └── test-strict.md
│   └── workflows/
│       └── traffic-light.md
├── production_artifacts/
│   ├── .gitkeep
│   └── spec.md
├── app_build/
│   └── .gitkeep
├── .git/
│   └── hooks/
│       └── post-commit
├── .echo_state.json
└── .echo_log.md
```

## How to Deploy in 60 Seconds
```bash
git clone https://github.com/YOURUSERNAME/antigravity-recursive-evolution-template.git my-project
cd my-project
# Paste settings.json into Antigravity Settings
# Restart Antigravity Agent
# Optional: Enable Loki Mode
echo "Swarm is now live. The agents will evolve forever."
```

## Phase Reference
| Phase | Name | Action |
|-------|------|--------|
| 1 | Jam Session | Brainstorm only — no mutations |
| 2 | Blueprint | Write plan → request green-light |
| 3 | Build | Execute → parse KPIs → recurse or halt |

## KPI Convergence Logic
- Improvement > 3% AND iterations < 15 → commit + re-trigger
- Degraded → git stash + rollback + new strategy
- Stalled OR iterations ≥ 15 → halt + log

Built for Google Antigravity 2026.
