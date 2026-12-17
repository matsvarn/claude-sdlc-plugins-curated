# Modifications from upstream

Upstream source: `google/elephant-goldfish-model` tag `v0.2.0` (commit `95a088f4348798a1e0053d026d27d9b4b81ec613`), Apache-2.0.

Changes in `0.2.0-curated.1`:

- Built the Claude distribution with `scripts/pack_plugin.py --target claude`.
- Removed `skills/egm-bootstrap/`, `agents/bootstrap_orchestrator.md`, and `.claude-plugin/agents/bootstrap_orchestrator.md` (optional setup skill that can invoke project formatters via `npx`).
- Updated `.claude-plugin/plugin.json` and `plugin.json` to remove the `bootstrap_orchestrator` agent entry and set version `0.2.0-curated.1`.
