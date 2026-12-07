# Demo freeze

Status: current plan
Read when: any change is proposed for this repo (WhatDwellsBelow-demo)

This repo is the finished vertical slice, frozen. It stays playable on
Pages (https://viraxvespa.github.io/WhatDwellsBelow-demo/) and is the
referential base for the full-game rebuild in the new `WhatDwellsBelow`
repo and the tools rebuild in `WhatDwellsBelow-tools`. Development
happens there, not here.

## What still lands here

- **Critical fixes** — a bug that breaks the shipped slice for players,
  or a broken Pages deploy, export, or archive.
- **Upkeep that keeps the slice verifiable** — nightly selftests, gates,
  and CI repairs, so the frozen demo stays provably working.
- **Version stamps on the 1.N.0 line** — this repo stamps 1.N.0 from
  the rename on. The line move itself (1.0.0) shipped with this policy.

## What never lands here

- New features, systems, enemies, or content.
- Refactors, cleanups, and reorganizations.
- Balance, feel, or design changes.
- Tool rebuilds (they happen in WhatDwellsBelow-tools; this repo's tools
  stay as they are, as part of the frozen record).

If a proposed change is not a critical fix or upkeep, it belongs in the
new repos. Bug reports about the demo are still triaged here; a fix
lands only if it clears the critical bar, otherwise the report is noted
for the new game.

Exceptions need the User's explicit say-so, named in the change itself.
