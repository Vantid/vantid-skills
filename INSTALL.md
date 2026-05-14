# Installing vantid-skills

## 1. Prerequisites

- [Claude Code](https://claude.com/claude-code) installed and working.
- WealthWatcher MCP server configured. Verify by running:
  ```
  /mcp
  ```
  in Claude Code and confirming `wealthwatcher` (or however you named it) shows tools like `search_assets`, `update_value`, etc.

## 2. Clone this repo

```bash
git clone https://github.com/<your-org>/vantid-skills.git
cd vantid-skills
```

(Replace the URL once you've pushed the repo to GitHub.)

## 3. Install the skills you want

Claude Code looks for skills in two places:

- **User-level** (available in every project): `~/.claude/skills/`
- **Project-level** (only in one project): `<project>/.claude/skills/`

For most users, **user-level** is what you want — install once, use everywhere.

### Install all skills (user-level)

```bash
mkdir -p ~/.claude/skills
cp skills/*.md ~/.claude/skills/
```

### Install a single skill

```bash
mkdir -p ~/.claude/skills
cp skills/sync-ibkr.md ~/.claude/skills/
```

### Symlink instead of copy (recommended for contributors)

If you're editing skills or want them to track upstream:

```bash
mkdir -p ~/.claude/skills
ln -s "$(pwd)/skills/sync-ibkr.md" ~/.claude/skills/sync-ibkr.md
```

## 4. Verify

In Claude Code, type `/` and confirm the skill (e.g. `/sync-ibkr`) appears in the autocomplete list.

You can also ask Claude:

> "What skills do you have available?"

The skill should appear in the response.

## 5. Per-skill setup

Each skill has its own prerequisites (e.g. running a gateway, registering for an API key). Open the skill's markdown file and read the first "Prerequisites" section before running it.

- [`sync-ibkr` prerequisites](skills/sync-ibkr.md#step-0--verify-prerequisites)

## Uninstall

```bash
rm ~/.claude/skills/sync-ibkr.md
```

(or whichever skills you no longer want)
