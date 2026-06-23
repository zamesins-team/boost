# Claude assets

Claude Code (and compatible runtimes) skills live here.

Each skill is a standard `SKILL.md` package. Install a skill by cloning it into
your skills directory:

```bash
git clone https://github.com/zamesins-team/boost.git /tmp/boost
cp -r /tmp/boost/claude/skills/new-vps-setup ~/.claude/skills/new-vps-setup
# or the cross-runtime alias used by Codex / Copilot / Gemini:
cp -r /tmp/boost/claude/skills/new-vps-setup ~/.agents/skills/new-vps-setup
```

Restart the agent session afterwards so the skill is picked up.
