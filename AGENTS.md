# AGENTS.md — building-in-public

Read the workspace `~/Work/AGENTS.md` and `RULES.md` first. This repo adds
content-specific rules on top.

## Role

This is the source of truth for Reverb256 content. Content is written here and
published from here. Other surfaces (reverb256.ca, socials, Substack) mirror it.
None of them is the origin.

## Content rules

- One piece per file, under `content/`.
- Frontmatter required: `title`, `date`, `status`, `surfaces`.
- Status vocabulary: `draft`, `reviewed`, `published`. Never claim published
  unless it is live.
- Voice: apply the Jeremy Voice Guide. Verdict first, plain words, no corporate
  vocab, no em dashes, dry humour where it fits.
- No invented names, no fake testimonials, no placeholder copy that ships.

## Publishing

Content reaches reverb256.ca through the blog PR gate (exact-head evidence, then
`ready-to-merge`). Socials syndicate from RSS on publish. Do not hand-post to
socials bypassing the gate.

## Git

Follow fleet git-hygiene and merge-policy in `homelab-ops/AGENTS-shared`. Do not
duplicate those blocks here. Check drift with `bin/agents-md-check.py --check`.

## Secrets

Never commit credentials, phone numbers, personal details, miner command lines,
pool accounts, or ntfy topics. sops for anything sensitive.