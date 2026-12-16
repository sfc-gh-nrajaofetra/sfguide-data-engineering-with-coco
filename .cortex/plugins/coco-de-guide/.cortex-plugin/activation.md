# coco-de-guide

Project-scoped plugin for the data engineering with CoCo guide. It bundles:

- **Skills** (`skills/`): workflows for this dbt project, such as creating new models that follow the conventions in `AGENTS.md`.
- **Subagents** (`agents/`): specialized agents the main agent can delegate dbt work to.
- **Hooks** (`hooks/hooks.json`): shell commands that run automatically around tool calls.
