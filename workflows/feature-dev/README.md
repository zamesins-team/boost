# Feature Dev

Feature Dev is a structured workflow for building non-trivial product and code
features with an AI agent.

The workflow asks the agent to:

1. restate the feature request in concrete terms;
2. inspect the repository and existing conventions;
3. ask material clarifying questions;
4. propose architecture options;
5. implement after approach approval;
6. review the result for quality, tests, and regressions;
7. summarize changes and validation.

## Adapters

### Codex

The Codex plugin adapter lives at:

```text
codex/plugins/feature-dev
```

The plugin exposes the `$feature-dev` skill.

Optional Codex custom agents live at:

```text
agents/codex/
```

## Provenance

This workflow is adapted for Codex from Anthropic's Apache-2.0 `feature-dev`
workflow.
