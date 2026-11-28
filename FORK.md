# This fork

A fork of **VIctory** (`Marvisak/VIctory`), via `trustno1-coder/VIctory-NVIDIA`.

- **License:** GPL-3.0-or-later, as the upstream project (see `LICENSE`).
  The one file with another license is named in the README.
- **No game data:** this repository contains the compatibility layer only.
  Nothing from the game, its dump, keys or assets is committed; the asset
  policy in `.gitignore` and `docs/asset-policy.md` is authoritative. Users
  supply their own files at runtime.
- **NVIDIA SDKs:** fetched by `scripts/get-nvidia-sdks.ps1` from NVIDIA, not
  committed (their own license).

## Base

- `.7` line: `VIctory-NVIDIA` at `df2daaf`.
- Local stable branch `safe` = `opt` (`d45c522`) + the two patches below.
- Branch `opt`: `df2daaf` + local/upstream CPU work:
  `42d45c9` (local .7 experiments + lock-free `has_pending`, upstream
  `2396eda`), `2cc8bf4` (shadow card.dirty batch + land binary search,
  upstream `225cba4`), `d45c522` (shared shadow copy state lock, upstream
  `0174844`).

## Patches on `safe`

1. `bc51411` / `1c68557` — **`targets_kept` VRAM threshold** from upstream
   `c9c5354` (the descriptor `neutral_for` half was tried and reverted: it
   created 2,154 new host-pipeline keys per build and did not fix the face
   flicker).
2. `b48db16` — **pool `HostList::upload` and shared buffers by size class**
   (`VICTORY_UPLOAD_POOL_MB`, 512 MB per kind). The `.7` upload path was one
   `CreateCommittedResource` + residency wait per copy; upstream `924911f`
   pools the same in newer trees. Measured neutral-to-small on this laptop;
   `VICTORY_UPLOAD_POOL_MB=0` turns it off.

Launcher defaults live outside this repository (`tools/nvidia-guardian.ps1`
in the workspace): DLSS **quality** (Balanced flickers the face at
1113×626), frame generation 2×, process priority `AboveNormal`.

## Branches kept for reference (not recommended as a base)

- `shaderopt`: `safe` + upstream `532127a` (SCC for `s_min`/`s_max`) and an
  adapted `1794979` (constant table starts after instructions). Stable, no
  fps gain; the constant-table change saved ~100–150 MB VRAM.
- `hybridsend`: copy-merge / hybrid send / wide-thread / refresh-skip
  experiments. The adjacent-`Step::Copy` merge is **unsound when source and
  destination ranges cross** and was not kept; the hybrid port (`VICTORY_PORT_*`)
  is a dead end on a discrete GPU (the section heap is read over PCIe at
  ~1 GB/s).

## Notes

- DLSS Balanced at 1113×626 flickers the character's face on this title;
  DLSS Quality (1280×720) is stable. Frame generation is not the cause.
  See `docs`/workspace notes for the isolation.
- Ray-tracing passes are dropped by design (no BVH); the water is bright
  because its RT reflection/refraction terms are missing, not because RT runs.
