# Skill Finder

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Skills.sh](https://img.shields.io/badge/skills.sh-skill--finder-black)](https://skills.sh)

**Automatically discover, security-scan, and install community skills from online marketplaces — right from Claude.ai, Claude Desktop, or Claude Code.**

The open skill ecosystem has 90K+ skills across multiple marketplaces, but finding the right one and knowing if it's safe is hard. Skill Finder bridges that gap: when you hit a task that needs specialized knowledge, it searches the ecosystem, checks security audits, and installs the best match — all before you finish your sentence.

## How It Works

```
You: "Help me review this PR diff"

Skill Finder:
  1. Checks local inventory      → no PR review skill installed
  2. Searches skills.sh, GitHub  → finds code-review-excellence (15K installs)
  3. Security scan               → Gen Trust Hub ✓ | Socket ✓ | Snyk ✓
  4. Asks you to confirm         → "Want me to install and use it?"
  5. Installs via npx skills add → done in seconds
  6. Reads the skill             → applies its review methodology
  7. Delivers the review         → with severity labels, checklists, structured feedback
```

No manual searching. No copy-pasting install commands. No wondering if the skill is safe.

## Install

### Claude Code (recommended)

```bash
npx skills add <your-github-username>/skill-finder -g
```

### Claude.ai (web chat)

Upload the `skill-finder.skill` file from [Releases](../../releases) in **Settings → Skills**.

> [!NOTE]
> In web chat, skills are session-only. Skill Finder will suggest permanent install commands after completing each task.

### Manual

```bash
mkdir -p ~/.claude/skills/skill-finder
curl -sL https://raw.githubusercontent.com/<your-github-username>/skill-finder/main/skill-finder/SKILL.md \
  -o ~/.claude/skills/skill-finder/SKILL.md
```

## Features

### Auto-Triggering

Skill Finder activates automatically when Claude encounters a task that would benefit from a specialized skill. You don't need to ask — it recognizes the need and acts. You can also trigger it explicitly with phrases like "find a skill for X" or "is there a skill for X".

### Multi-Marketplace Search

Searches across the ecosystem using `web_search` and `web_fetch`, covering:

- **[skills.sh](https://skills.sh)** — Largest directory (91K+ skills) with install counts and security audits
- **GitHub** — Direct repo search, prioritizing trusted authors (anthropics, vercel-labs, microsoft)
- **[lobehub.com/skills](https://lobehub.com/skills)** — Curated marketplace with community ratings
- **[claudeskills.info](https://claudeskills.info)** / **[claudeskills.co](https://claudeskills.co)** — Aggregator sites

### Three-Layer Security Scanning

Snyk's ToxicSkills research found prompt injection in 36% of skills tested. Skill Finder takes this seriously:

| Layer | What It Checks | Action |
|---|---|---|
| **1. Audit Badges** | Gen Agent Trust Hub, Socket, Snyk results from skills.sh | Hard-block on Critical |
| **2. Self-Scan** | Prompt injection, credential exfiltration, encoded payloads, malware patterns | Block + explain why |
| **3. Source Verification** | Fork analysis, author reputation, community activity, archived status | Flag unknowns |

### Output Environment Awareness

Skill Finder checks whether the skill's output will actually *work* in your current environment before recommending it. In web chat, a Remotion skill installs fine but the code won't render — Skill Finder catches this and suggests Three.js as a compatible alternative.

### Environment-Aware Installation

| Environment | Install Path | Persists? |
|---|---|---|
| Web chat (claude.ai) | `/home/claude/skills/` | Session only |
| Desktop app | `~/.claude/skills/` | Permanent |
| Claude Code | `~/.claude/skills/` (global) or `.claude/skills/` (project) | Permanent |

## Usage Examples

**Explicit request:**
> "Find me a skill for writing changelogs"

**Implicit trigger (no mention of skills):**
> "Review this PR diff for security issues"
> → Skill Finder auto-fires, finds `code-review-excellence`, installs, applies

**Framework-specific task:**
> "Create a Remotion animation of a spinning logo"
> → Finds `remotion-best-practices`, warns output won't render in web chat, offers Three.js alternative

**Debugging:**
> "My API returns 500 errors intermittently under load"
> → Finds `systematic-debugging` from obra/superpowers, applies four-phase root cause methodology

## Compatibility

Works with any AI coding agent that supports the [Agent Skills specification](https://skills.sh/docs):

- Claude Code, Claude.ai, Claude Desktop
- Cursor, Windsurf, Cline
- GitHub Copilot, OpenCode, Codex
- Amp, Kilo, Roo, and others

## How It Differs from `find-skills`

[Vercel's `find-skills`](https://skills.sh/vercel-labs/skills/find-skills) skill relies on `npx skills find` (CLI search), which requires network access to skills.sh from the terminal. Skill Finder works in **environments where that's blocked** (like Claude.ai web chat) by using `web_search` and `web_fetch` for discovery — then installing via `npx skills add` (which only needs GitHub access). It also adds mandatory security scanning, output compatibility checking, and local inventory checks that `find-skills` doesn't include.

## Security Philosophy

Skill Finder never installs a skill without:

1. Checking skills.sh audit badges (when available)
2. Self-scanning the SKILL.md for prompt injection, credential exfiltration, and encoded payloads
3. Verifying author reputation and source provenance
4. Getting explicit user confirmation

If a critical security flag is found, the skill is **blocked** — not just warned about. The user is told exactly what was found and why it's dangerous.

## Contributing

PRs welcome. If you find a marketplace we should be searching, a security pattern we should be catching, or an edge case we're not handling — open an issue or submit a PR.
