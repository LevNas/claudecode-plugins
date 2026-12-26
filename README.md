# claudecode-plugins

Claude Code plugin marketplace by LevNas.

## Usage

```bash
# Add this marketplace
/plugin marketplace add LevNas/claudecode-plugins
```

## Available Plugins

| Plugin | Description | Install |
|--------|-------------|---------|
| [ccmemo](https://github.com/LevNas/ccmemo) | Persist knowledge and plans across Claude Code sessions | `/plugin install ccmemo@levnas-plugins` |
| [ccresmon](https://github.com/LevNas/ccresmon) | Resource monitor hook (memory/CPU/disk I/O checks) | `/plugin install ccresmon@levnas-plugins` |
| [ccevolve](https://github.com/LevNas/ccevolve) | Self-improving workflow for Claude Code | `/plugin install ccevolve@levnas-plugins` |
| [ccorch](https://github.com/LevNas/ccorch) | tmux pane orchestration: separate sessions for cross-repository and supervised work | `/plugin install ccorch@levnas-plugins` |
| [ccaudit](https://github.com/LevNas/ccaudit) | Audit-trail capture for AI-assisted work (Stop-hook flush + /audit-flush) | `/plugin install ccaudit@levnas-plugins` |
| [ccguard](https://github.com/LevNas/ccguard) | Deterministic guards (blocks AI attribution in commits, gates Claude's pushes and gh posts) | `/plugin install ccguard@levnas-plugins` |
| [ccharness](https://github.com/LevNas/ccharness) | Harness: leaf agent catalog, parallel worktrees, scaffold, ship, worktree cleanup, hard-deny floor hook | `/plugin install ccharness@levnas-plugins` |
| [ccwrite](https://github.com/LevNas/ccwrite) | Japanese writing: norms, channel/recipient router, batch copy-editor, warn-only Markdown rendering checks | `/plugin install ccwrite@levnas-plugins` |
| [ccreview](https://github.com/LevNas/ccreview) | Merge-time review gate (prototype): perspective reviewers, command gates, bounded auto-fix loop with an allowlist hook on the fix agent | `/plugin install ccreview@levnas-plugins` |

## For Plugin Developers

- [Development Guide](docs/development-guide.md) — directory layout, SKILL.md frontmatter rules, plugin.json conventions, new plugin checklist
- [SKILL.md Linter](scripts/lint-skills.sh) — central linter enforcing the 4 required frontmatter fields (`name` / `description` / `license` / `allowed-tools`) and file-size/TOC conventions

```bash
# Lint a plugin
bash scripts/lint-skills.sh ~/src/github.com/LevNas/ccmemo

# Lint all LevNas plugins at once
bash scripts/lint-skills.sh \
  ~/src/github.com/LevNas/ccmemo \
  ~/src/github.com/LevNas/ccevolve \
  ~/src/github.com/LevNas/ccorch \
  ~/src/github.com/LevNas/ccresmon
```
