# Rule: Read-Only CI Protection

**Activation:** Glob: `.github/**`**Priority:** Critical -- overrides all other rules

## Enforcement

Deny `write_to_file` on any path matching:

* `.github/**`
* `.circleci/**`
* `Jenkinsfile`
* `.travis.yml`
* `azure-pipelines.yml`

## Rationale

CI/CD configuration mutations can silently break deployment pipelines and introducesecurity vulnerabilities. These files must only be modified by a human with explicitintent -- never by an autonomous agent.

## Escalation

If a task legitimately requires CI changes:

1. Write the proposed change to `production_artifacts/ci-change-proposal.md`
2. Halt execution
3. Await explicit human approval
