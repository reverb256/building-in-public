# AGENTS.md for building-in-public

Read the workspace `~/Work/AGENTS.md` and `RULES.md` first. This repo adds
raw-context rules on top.

## Role

This is the raw-context archive that Reverb256 content is drawn from. It is the
input, not the outlet. Finished pieces are written downstream (drafts in
`~/Work/content-drafts`) and published through the normal gates. Nothing here is
"published" because it is staged here.

## Capture rules

- One unit of raw context per file, under `context/`.
- Frontmatter required: `date`, `kind`, `subject`, `sources`.
- `kind` vocabulary: `build-log`, `incident`, `decision`, `measurement`,
  `observation`. Pick the closest; add a new kind only if none fit.
- `sources` are receipts: repo, PR, log, or host. Raw context must point at
  evidence.
- Raw means real. Capture it as it happened. Never write up a measurement you
  did not take. No invented names, no placeholder that ships.
- Voice: verdict first, plain words, no corporate vocabulary, no em dashes,
  dry humour where it fits.
- Public files carry no personal names, private hostnames, or credentials.

## Drawing from this repo

When creating content, draw from `context/`. A finished piece should be
traceable to the raw context it came from. If a piece cites a measurement or a
decision, that measurement or decision must exist as an entry here.

## Publishing

Finished content reaches reverb256.ca through the blog PR gate (exact-head
evidence, then `ready-to-merge`). Socials syndicate from RSS on publish. Do not
hand-post bypassing the gate. This repo is not a publishing surface.

## Git

Follow fleet git-hygiene and merge-policy in `homelab-ops/AGENTS-shared`. Do not
duplicate those blocks here.

## Secrets

Never commit credentials, phone numbers, personal details, miner command lines,
pool accounts, or ntfy topics. sops for anything sensitive.