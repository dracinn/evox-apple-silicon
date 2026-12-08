# Evolution X for Apple Silicon

Custom ROM distribution for Apple Silicon Macs — Evolution X and future ROMs.

## Structure
- `channels/<channel>/` — signed catalogs per release channel
- Releases carry the OS payload zips
- Installer: EvoX fork of the aurora installer (see evox-installer branch/fork)

## Machine support
Current: MacBookAir10,1 (j313, M1 2020). expanding per-device as qualification lands.

## Repo boundary

This repo owns **user-facing distribution** (channels, catalogs, installer docs). Project internals belong in evox-m1-status; contracts in apple-silicon-multios. Link, don't duplicate.
