# Changelog

All notable changes to this project will be documented in this file.

## [1.0.0] - 2026-04-15

### Added

- Initial release of Skill Finder
- Multi-marketplace search (skills.sh, GitHub, lobehub, claudeskills.info, claudeskills.co, atcyrus.com)
- Three-layer security scanning (skills.sh audit badges, self-scan for prompt injection/exfiltration, source verification)
- Environment detection (web chat, desktop app, Claude Code)
- Output environment awareness — catches framework incompatibilities before installing
- Local inventory check before searching
- Installation via `npx skills add` with manual download fallback
- Post-install verification with YAML frontmatter validation
- Installation logging on desktop for cross-session awareness
- Compatibility matrix for web chat artifact constraints
- Deduplication across marketplaces
- Fallback chain when primary sources are unreachable
- Scope assessment to avoid installing oversized skills for focused tasks
- Shared resource dependency detection for multi-skill repos
- Edge case handling: no results, conflicts, archived repos, unmaintained skills
