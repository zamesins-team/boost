# Boost

Boost is a catalog of reusable assets for AI-assisted development: workflows,
plugins, skills, agent profiles, templates, and documentation.

The repository is intentionally not tied to one agent runtime. Platform-specific
packages live under their platform directory, while `catalog.json` describes the
portable catalog entries.

## Structure

```text
boost/
├── catalog.json
├── .agents/plugins/marketplace.json
├── codex/
│   └── plugins/
│       ├── feature-dev/
│       └── new-vps-setup/
├── claude/
│   └── skills/
│       └── new-vps-setup/
├── agents/
│   └── codex/
├── workflows/
│   └── feature-dev/
├── templates/
└── docs/
```

## Codex marketplace

Codex can install compatible plugins from this repository through the marketplace
file at `.agents/plugins/marketplace.json`.

Install the marketplace:

```bash
codex plugin marketplace add https://github.com/zamesins-team/boost.git
```

Install the Feature Dev plugin:

```bash
codex plugin add feature-dev@boost
codex plugin list
```

After installation, restart Codex or open a new chat.

Use it in Codex:

```text
Use $feature-dev to build this feature.
```

## Current catalog items

### Feature Dev

`feature-dev` is a guided end-to-end feature development workflow. It helps an
agent move deliberately through discovery, codebase exploration, clarifying
questions, architecture design, implementation, quality review, and summary.

Codex adapter:

```text
codex/plugins/feature-dev
```

Optional Codex custom agents:

```text
agents/codex/feature-code-explorer.toml
agents/codex/feature-code-architect.toml
agents/codex/feature-code-reviewer.toml
```

Copy optional agents manually if you want Codex to use them outside the plugin:

```bash
git clone https://github.com/zamesins-team/boost.git /tmp/boost
mkdir -p ~/.codex/agents
cp /tmp/boost/agents/codex/*.toml ~/.codex/agents/
```

### New VPS Setup

`new-vps-setup` turns a fresh Ubuntu VPS into a production-ready server that
maintains itself, aimed at people doing it for the first time. It covers SSH key
login (password auth disabled), automatic security updates, UFW, fail2ban,
optional Docker and nginx + HTTPS via Let's Encrypt, automated restic offsite
backups with a mandatory restore drill, monitoring, and a maintenance routine —
with safe-by-default choices instead of expert shortcuts.

Codex plugin (installable via the marketplace):

```text
codex/plugins/new-vps-setup
```

```bash
codex plugin add new-vps-setup@boost
```

Then use it in Codex:

```text
Use $new-vps-setup to set up and harden a new Ubuntu VPS for production.
```

Claude Code / cross-runtime skill (manual copy):

```text
claude/skills/new-vps-setup
```

```bash
git clone https://github.com/zamesins-team/boost.git /tmp/boost
cp -r /tmp/boost/claude/skills/new-vps-setup ~/.claude/skills/new-vps-setup
```

## Adding new assets

Use these conventions:

- Codex plugins: `codex/plugins/<name>/`
- Codex standalone skills: `codex/skills/<name>/`
- Other agent adapters: `<platform>/<asset-type>/<name>/`
- Portable workflow descriptions: `workflows/<name>/`
- Reusable templates: `templates/<name>/`

When adding a Codex plugin, also update:

- `.agents/plugins/marketplace.json`
- `catalog.json`

## License

Apache-2.0 unless a subdirectory states otherwise.
