<!-- templates v1.3.0: agent/ag-kit.md -->
# AG Kit

[AG Kit](https://github.com/vudovn/ag-kit) adds specialist roles, skills and workflows to `.agents/`. Run these commands from the project root.

## Install

If the project already has an `.agents/` folder, preview the changes with `npx @vudovn/ag-kit init --dry-run` and check for conflicts with existing skills before installing.

```bash
npx @vudovn/ag-kit init
```

For existing projects, copy the [agent roles and model selection section](../agents.md/base.md#agent-roles-and-model-selection) into the project's `AGENTS.md`.

## Update

Review the preview before applying the update. See the [upstream migration guide](https://github.com/vudovn/ag-kit/blob/main/MIGRATION.md) for conflicts and rollback.

```bash
npx @vudovn/ag-kit update --dry-run
npx @vudovn/ag-kit update
```
