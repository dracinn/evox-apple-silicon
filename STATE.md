# STATE — aligned with apple-silicon-multios master plan
Updated: 2026-12-08

## Role
User-facing distribution: signed channel catalogs, releases carry OS payloads, installer fork.

## Current state
landing page + channel skeleton

## Deployed / live
n/a yet — no releases

## Pending
- first release needs pinned manifest + signed catalogs

## Cross-repo rules
- Interface contracts live in `apple-silicon-multios/interfaces/` — implement, don't redefine.
- Build orchestration lives in `evox-build-infra` — don't fork pipeline logic into this repo.
- Nothing is released unless pinned in `evox-m1-manifest/pins/`.
