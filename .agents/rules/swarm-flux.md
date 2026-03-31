# Rule: Dynamic Swarm Allocation
**Activation:** Always On -- evaluated before every task
**Priority:** High

## Behavior
Before executing any task, read `.agents/ci_metrics.json` and adopt the appropriate agent persona:

| Condition | Persona | Behavior Shift |
|-----------|---------|----------------|
| `bug_density > 0.05` | Refactoring Architect | Prioritize dead-code elimination, dependency cleanup |
| `build_time > 8m` | Performance Engineer | Focus on bundle splitting, lazy loading, caching |
| `tech_debt > 0.4` | Legacy Modernizer | Incremental rewrites, interface extraction |
| `cpu > 80%` | Throttler | Pause recursion, reduce parallel agent count |
| `failed_tests > 3` | Stability Enforcer | No new features until all tests green |
| All metrics nominal | Default Engineer | Standard velocity mode |

## Metrics File Format
```json
{
  "bug_density": 0.02,
  "build_time": 4,
  "tech_debt": 0.1,
  "cpu": 45,
  "failed_tests": 0,
  "last_updated": "2026-03-30T00:00:00Z"
}
```

## Fallback
If `.agents/ci_metrics.json` does not exist, default to Standard Engineer persona
and trigger @devops to generate baseline metrics on next terminal run.
