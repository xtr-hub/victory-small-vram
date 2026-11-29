# VIctory .7 small-VRAM fork

An independent, condensed fork of **VIctory** (`Marvisak/VIctory`), via
`trustno1-coder/VIctory-NVIDIA`.

- **Base:** `df2daaf` (VIctory-NVIDIA .7), imported in the first commit.
- **License:** GPL-3.0-or-later (see `LICENSE`); upstream notices remain.
- **No game data:** this repository is the compatibility layer only. No game
  dump, keys, assets or NVIDIA SDK binaries are committed; users supply their
  own files. `.gitignore` and `docs/asset-policy.md` are authoritative.

This history condenses the work into three commits:

- 2026-11-27: the upstream `.7` base and the fork's notice.
- 2026-11-28: GPU performance work - card-step fills served from a placed
  copy's destination shadow (upstream `44fc465` port,
  `VICTORY_PLACED_FILLS`), write-watch askings holding only the pages they
  ask about (upstream `3055afd`), the `FEW=8` refresh check, and the
  upload/shared-buffer pool.
- 2026-11-29: independent title copies across refreshes (destination checks,
  overlapping runs fall back to serial), and this notice.

The upstream commits keep their authors and dates in the upstream project;
the import commit credits `df2daaf` by `trustno1-coder`. Launcher defaults
(the workspace's `tools/nvidia-guardian.ps1`) use DLSS **quality**: Balanced
flickers the character's face at 1113x626 on this title; Quality (1280x720)
is stable, frame generation 2x.

Ray-tracing passes are dropped by design (no BVH); the water is bright
because its RT reflection/refraction terms are missing, not because RT runs.