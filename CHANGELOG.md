# Changelog

## 0.1.1

- Updated to Horizon build `c666da0` (game 26.3).
- Seed messages no longer show in chat unless something is wrong. See `/lodseed status`.
- Generated far terrain now waits for nearby terrain while you join.

## 0.1.0

- First release.
- `/lodseed set`, `clear`, `radius` and `status`.
- Generates far terrain on servers from a known seed.
- Mod-generated far terrain is cached on disk.
- Checks seed hash and soft-compares against known real chunks.
