# building-in-public

The source of truth for Reverb256 content.

This repo holds what we ship, what breaks, and what we learn. Essays, release
notes, build logs, and the decisions behind them. If it carries the Reverb256
name in public, it is tracked here first.

## Why this exists

Content scattered across blogs, social, and drafts is not a source of truth. It
is a pile. This repo is the one place content is written, versioned, and
published from. Everything else (reverb256.ca, socials, Substack) is a mirror of
what lives here.

## How it works

- `content/` holds the work in progress and finished pieces. One piece per file.
- Each piece carries a frontmatter header: title, date, status, surfaces.
- Status is honest: `draft`, `reviewed`, `published`. A piece is not published
  because it is staged.

## Principles

Easy like Apple, secure and proliferate like Bitcoin, AI-forward. Every piece
here should be readable by a human and by an agent, verifiable, and forkable.
See `AGENTS.md` for the working rules and `llms.txt` for the agent-facing
summary.

## Honesty law

Prepared is not posted. Approved is not submitted. Live is not measured. A piece
is not published until it is live and measured.