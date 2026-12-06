---
name: "security-audit"
description: "Run a multi-phase security audit of [APP_NAME] with independently verified, machine-readable findings. Use before a release, after a dependency or auth change, or when asked to security audit this codebase."
---

<!-- templates v1.2.0: skills/security-audit/SKILL.md -->

# Security Audit

Wraps the [Cloudflare security-audit skill](https://github.com/cloudflare/security-audit-skill) (MIT) for [APP_NAME]. It reports findings. It never changes code: the developer decides what to fix.

The upstream skill is installed with the Skills CLI, not copied into this repository. Do not edit its files.

## Steps

1. **Get the skill.** If `security-audit` is not in the agent's skills list, run from the repository root:
   ```
   npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit
   ```
   If it fails (no network, no Node.js), tell the developer and stop.
2. **Run it.** Follow the installed skill's `SKILL.md`. It needs Node.js for its validators and an agent that can run parallel sub-agents. Without an OS-enforced sandbox it keeps leads as `needs_validation` and does not run target code. Say so in the report.
3. **Scope.** [SCOPE_NOTE: name paths to skip or focus on, for example "ignore `node_modules/`, `android/`, `ios/`; focus on `src/` and auth code". Delete if the whole repository is in scope.]
4. **Output.** Findings go outside the repository (default `~/security-audit-skill/<repo-name>/run-<N>`). Do not commit them.
5. **Report.** Short list ranked by severity. Each item has file and line, the cause, and the fix. Mark unverified leads as such.

## Notes

- Pair with the `safe-anything` CI workflow (`workflow-templates/safe-anything.yml`): the workflow catches known patterns on every pull request; this audit is a deeper manual pass.
- A clean audit is not proof of safety.
- Project-specific security rules belong in this file.
