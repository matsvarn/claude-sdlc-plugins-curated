# Curated Claude Code SDLC plugins

Three hook-free, pinned Claude Code plugins curated from public open-source repositories for offline and restricted environments.

## Included plugins

| Plugin | Version | Upstream | Pinned commit | License | Scope |
|---|---|---|---|---|---|
| `plugins/egm` | `0.2.0-curated.1` | `google/elephant-goldfish-model` (`v0.2.0`) | `95a088f4348798a1e0053d026d27d9b4b81ec613` | Apache-2.0 | 7 skills, 9 agent roles, 0 hooks, 0 scripts |
| `plugins/superpowers` | `7.1.0-curated.1` | `obra/superpowers` (`v7.1.0`) | `522986dabe61efd8bee711a6ffe30df679cf6195` | MIT | 14 skills, 9 shell scripts, 3 JS helpers, 0 hooks |
| `plugins/mattpocock-skills` | `1.3.2-curated.1` | `mattpocock/skills` | `0cf239c83ccd814b53e8d526dd7bef0e9a49aca3` | MIT | 17 tracker-free skills, 1 shell template, 0 hooks |

## Changes from upstream

### Google EGM (`plugins/egm`)

- Packed the Claude distribution using Google's `scripts/pack_plugin.py --target claude` (excludes website and test files).
- Removed the optional `egm-bootstrap` skill and `bootstrap_orchestrator` agent because it can run project formatters via `npx`.
- See `plugins/egm/CHANGES.md` for the Apache-2.0 modification log.

### Superpowers (`plugins/superpowers`)

- Removed `hooks/` (the automatic `SessionStart` hook), `skills/diagnosing-superpowers/` (`api.github.com` lookups), root `package.json`, tests, and non-Claude adapters.
- Applied three small patches recorded in `patches/superpowers.patch`:
  1. `skills/using-git-worktrees/SKILL.md`: ask before running `npm`, `pip`, `poetry`, `cargo`, or `go mod download`.
  2. `skills/receiving-code-review/SKILL.md`: replace `gh api` thread replies with platform-neutral review thread wording.
  3. `skills/brainstorming/scripts/server.cjs`: remove the external `primeradiant.com` logo request.

### Skills by Matt Pocock (`plugins/mattpocock-skills`)

- Kept all 17 tracker-free skills: `grill-me`, `grilling`, `grill-with-docs`, `to-questionnaire`, `wait-what`, `prototype`, `domain-modeling`, `codebase-design`, `improve-codebase-architecture`, `tdd`, `diagnosing-bugs`, `code-review`, `research`, `retro`, `handoff`, `teach`, `writing-for-agents`.
- Omitted the 8 setup and issue-tracker skills (`setup-matt-pocock-skills`, `ask-matt`, `to-spec`, `to-tickets`, `triage`, `wayfinder`, `implement`, `implement-spec`), `wizard` (`gh secret`), `pr`, root `package.json` / `package-lock.json`, and `skills/misc/`.
- Applied two small patches recorded in `patches/mattpocock-skills.patch`:
  1. `skills/engineering/improve-codebase-architecture/`: deleted `HTML-REPORT.md` (external Tailwind/Mermaid CDNs) and updated `SKILL.md` to emit self-contained offline HTML.
  2. `skills/engineering/code-review/SKILL.md`: removed the `/setup-matt-pocock-skills` and tracker-doc prerequisite.

## Usage

Register this repository as a Claude Code plugin marketplace or copy individual folders from `plugins/` into your own marketplace repository:

```sh
claude plugin marketplace add https://github.com/matsvarn/claude-sdlc-plugins-curated.git
claude plugin install egm@claude-sdlc-plugins-curated --scope project
claude plugin install superpowers@claude-sdlc-plugins-curated --scope project
claude plugin install mattpocock-skills@claude-sdlc-plugins-curated --scope project
```

## License

Each plugin retains its upstream `LICENSE` file inside its directory (`Apache-2.0` for `plugins/egm`, `MIT` for `plugins/superpowers` and `plugins/mattpocock-skills`).
