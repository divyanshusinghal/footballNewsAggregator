# CLAUDE.md — project instructions for Claude Code

## Project context (read first)

**This is a personal hobby project, not a production system.**

- One owner, running it at home for fun and learning. No SLAs, no paying users, no ops team.
- Prefer the **simplest design that works** and is easy for a beginner to understand and maintain.
- Avoid enterprise-grade machinery (formal DR drills, scorecards, elaborate accounting,
  multi-layer verification) unless the owner explicitly asks for it.
- When a design document proposes something heavier, treat it as an **upper bound / future
  option**, and implement the lightweight version first.
- Keep the non-negotiables that matter even for a hobby: never invent match data, cite
  sources, don't leak API keys, don't scrape without permission, respect provider quotas
  and terms, keep AI optional.
- Explain technical choices in beginner-friendly language. The owner develops on Linux.

## Design documents

- `docs/ARCHITECTURE.md` (v0.2) and `docs/ARCHITECTURE_AMENDMENTS_v0.2.1.md` describe the
  intended architecture. They were written to a production standard; scale them down
  per the project context above.
