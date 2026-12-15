# ME Library (`me-lib`)

This private repository stores searchable Markdown editions of 121 works by Karl Marx and Friedrich Engels (`175 MB` total) for people and AI agents.

## Directory Structure

```text
me-lib/
├── AGENTS.md                  Rules for AI agents
├── CLAUDE.md                  Pointer to AGENTS.md for Claude Code
├── GEMINI.md                  Pointer to AGENTS.md for Gemini CLI
├── indexes/
│   └── catalog.md             Full index of all 121 texts with authors and sizes
└── library/
    ├── MECW/                  50 volumes of Marx & Engels Collected Works (English, 82.9 MB)
    ├── Critical-Editions/     64 critical historical editions (MEGA and Jahrbuch, 87.3 MB)
    └── Standalone-Works/      7 standalone manuscripts and monographs (4.6 MB)
```

## Current Contents

| Collection | Files | Size | Folder |
| --- | --- | --- | --- |
| Marx & Engels Collected Works (MECW) | 50 | 82.9 MB | `library/MECW/` |
| Critical Editions | 64 | 87.3 MB | `library/Critical-Editions/` |
| Standalone Works | 7 | 4.6 MB | `library/Standalone-Works/` |

## Use With an Agent

Open this folder in Claude Code, Gemini CLI, Pi, DeepSeek, or Cursor. The agent reads [AGENTS.md](AGENTS.md), uses [indexes/catalog.md](indexes/catalog.md) to locate volumes, and searches `library/` with exact citations.
