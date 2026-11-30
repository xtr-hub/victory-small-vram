# 2026-11-30 findings (main3, RTX 5060 Laptop 8 GB)

## Visual correctness: flicker and purple windows

- `VICTORY_WAVE_FOLDED=1` corrupts one wave64 reflection/alpha path: purple/rainbow windows and water noise.
- `VICTORY_WAVE_FOLDED=0` (wave-off) is clean in stills but **refuses 20 compute programs** (listed by
  `VICTORY_SHADER_NAMES=1 victory shaders`): 12 `CS_TemporalResolve*`, 4 `CS_ScreenProbes_TraceRays_BVH_*`,
  2 `CS_DeferredGather_*`, 2 `CS_CollectTriangles*`. Their dispatches never run -> shadows and many
  objects flicker (missing lighting gather / temporal resolve / probe traces).
- Fix kept: **folded=1 plus `VICTORY_WAVE_FOLDED_SKIP`** for the six alpha/water temporal-resolve
  containers (the purple/water culprits). Digest prefixes (fold-dump names, 16 hex):
  `1f4597795b568350, 5f1d2f315d91a786, 69c8ca4f2530b564, 751492cab00e6ba0, abdf35fa81019d37, cdbeec94723fcd7a`.
  The other 14 of the 20 run folded and fix the flicker. Visual checks: `foldskip-a/b/c.png`,
  `diag-a/b.png`, `leaveray-a/b.png`, `room70.png` — all clean (windows, water, shadows).
- `FOLDED_SKIP` matching by program name failed (names are not in the container parts for these);
  matching now accepts a 16-hex container digest prefix (`fold_named`).

## GPU: ray tracing is all-miss, so some trace kernels are pure waste

- Play defaults `VICTORY_BVH_MISS=1`: every ray misses, light comes from the ambient stand-in.
- Safe drop (visuals unchanged): the four `CS_ScreenProbes_TraceRays_BVH_*` containers
  `0f9382de73901605, ca91c1392fd098a4, d5f6125b52723fc9, f76abe011ea678b3`.
  They are in `VICTORY_LEAVE_OUT` together with the two default face-relocation/heat-haze hashes.
- **Unsafe**: dropping `CS_RaytraceVBuffer_*` and `CS_IrradianceCache_ShadowTrace_*` leaves stale
  V-buffer data and paints green/blue blocks over the water (`rtcut-a.png`). Reverted.
- Shadow trace drops (`CS_TraceShadowRays_*`, `CS_RTShadowTrace32*`, `CS_RTDistantShadowTrace*`,
  raytraced masks) tested separately; see the run log at 16:06.

## VRAM: the 1% low is a memory-pressure story

At 10.9k draws with `VICTORY_TEXTURE_ROOM_PERCENT=80`: card 6983/6923 MB, Streamline
"Exceeded VRAM budget" every frame, texture queue 11179 due, oldest 97 frames late, one
memory wait of 1058 ms. Texture refreshes 68 ms/frame (44 ms waiting for title memory).
Lowering to **70%** (line 4850 MB) gives: 0 warnings, 157 due / 8 frames late, and p99
**261-270 ms, shown 1% low 7.4-7.7** at >=8000 draws (364-124 frames), against
**325-328 ms / 6.1** at 80%. Visual clean. Kept at 70.

## Rejected

- `VICTORY_RELAY=3`: DLSS Frame Generation stops (`0 presents with it on`); the relay stage
  conflicts with the FG present path. Reverted to the play default (2).
- `VICTORY_TEXTURE_ROOM_PERCENT=70` does not remove the over-budget total, but it does keep the
  texture queue short; the p99 gain is real and repeatable.

## Measurement and tooling

- The frame log (`each (0.1 ms): ...`) is compiled only with `--features diagnostics`;
  `cargo build --release --locked -p victory --features diagnostics` -> 18.3 MB exe.
- `low-fps.ps1 -MinDraws 8000 -FrameGen 2` needs >=10 frames at that draw weight.
- `nvidia-guardian.ps1` now always appends `_analysis/goal-set.txt` to `-Set`; PowerShell's
  argument binding was dropping the last entry (TEXTURE_ROOM_PERCENT never reached play).
- `VICTORY_TRANSLATE_ONLY=<16hex,...>` now also filters `victory shaders` (precompile), so a
  fold/skip change can be tested on a few containers in ~10 s instead of 5 min.

## Current best config (goal-set.txt)

folded=1; FOLDED_SKIP = the six alpha/water digests above; LEAVE_OUT = two defaults + four
screen-probe traces; TEXTURE_ROOM_PERCENT=70; THIN=4/WIDE=6/FAST=6; MEMORY_CARD_MB=4000;
TARGETS_ROOM=1536; AMBIENT=0.5/AIR=0.8; WATER_LIGHT=0; DUE_INDEX=1; TEXTURE_NO_WAIT=0;
DLSS Quality 720->1080, FG 2x.

## Later experiments (16:00-16:25)

- Shadow trace kernels in LEAVE_OUT (36 hashes: `CS_TraceShadowRays` BVH variants, `CS_RTShadowTrace32*`,
  `CS_RTDistantShadowTrace*`, raytraced masks): visuals clean, but p99 262.9 ms / 7.61 shown against
  261-270 / 7.4-7.7 without them — no gain, reverted to the six-hash list.
- `VICTORY_GUARD_HOT=50`: guards lock waits 60.6 -> 44.6-52.7 ms, but p99 279.6 ms over 479 frames
  (median 123.4) against 261-270 ms — no stable gain, reverted.
- Best measured configuration stays: folded=1 + six alpha/water skips + four screen-probe trace
  drops + `TEXTURE_ROOM_PERCENT=70`. p99 261-270 ms, shown 1% low 7.4-7.7 at >=8000 draws, visuals clean.
- Next source leads: page-fault cost inside the 39 ms copies (3763 faults/frame, `rep movsb` at ~2 GB/s),
  the guards' single lock (44-60 ms across threads), and the submitting thread's refresh copies (~30 ms).
- `VICTORY_CARD_STEPS_JOIN=1024`: card copies 2751 -> 1458/frame, bytes 1087 -> 599 KB, fills 4184 -> 2194;
  p99 257.3 ms / 7.77 shown over 450 frames (median 111.5), slightly better than 261-270. Kept.
- The submitter's 103 ms: lists' steps 45.7 (refresh copies 26-31), card-memory copies 16.8, card-step
  planning 14.7, heap records 12.4, write watch 6.7. Next: guards' lock sharding and page-fault batching.
- `VICTORY_WIDE_THREADS=8` (from 6): submitter 99-103 -> 84.7 ms and front refresh copies 23-34 -> 15.4 ms,
  but p99 296 ms / 6.75 shown over 441 frames (tail worse: p95 250.9) against 257-289 / 6.9-7.8.
  The extra helpers contend with the title's 14 threads. Reverted to 6.
- `VICTORY_FRAMEGEN_ROOM_RESERVE=1` with room=70: the reserve keeps 650 MB for render targets,
  total card use 7775 MB, VRAM warnings 990, texture queue 338 due. Much worse; removed. The
  room=70 improvement depends on *not* holding that reserve (play removes it when the percent is set).
- `TEXTURE_ROOM_PERCENT=65`: VRAM warnings 186 (against 405 at 70 in the same heavy scene) and a
  healthy queue (22 due / 0 frames), but p99 311-332 ms / 6.0-6.4 shown over 472+199 frames against
  257-289 / 6.9-7.8 at 70. Too many evictions, more re-uploads in the tail. Reverted to 70.
- Guards sharding: deferred. GUARD_HOT already cut the guards' waits without moving p99, so the
  single lock is not the tail's cause; the tail follows card-memory pressure (7115/6960 MB in the
  heaviest scenes) and its memory waits.
- `VICTORY_LAZY_COMPARE_MB=16`: the lazy compare path (hot/forced/sweep pieces, hashes kept) left
  373k pieces out and found 3,985, but p99 501-539 ms / 3.7-4.0 shown (median 160 vs 122). The
  bookkeeping and delayed finds cost more than the 2.2 GB of card compares it avoids. Removed.
- `CS_IrradianceCache_ShadowTrace*` (2 containers) added to LEAVE_OUT: p99 449-466 ms / 4.3-4.5 shown,
  worse than 257-289 / 6.9-7.8; the passes matter (or their absence stalls later work). Reverted.
- The refresh sift's 49 GB/frame of checked spans comes from `Batch::add` unioning one shadow's
  ranges into `min..max`; `Shadow::update` is page-granular, so the union only inflates the epoch
  checks (2-10 ms), not the copied bytes. A disjoint-range batch is a candidate but not yet done.
- `VICTORY_NEW_BATCH=1`: journal read locks 77-106 -> 72 (3.4 ms) but guards waits 55.8 -> 124.5 ms
  (the batched journal read holds the lock while the guards need it); p99 392-475 ms / 4.2-5.1 shown.
  Removed. The lock order in the batched path is the problem, not the batching idea.
- `VICTORY_GUARD_REST=10000` (3 ms default): preparing 101-122 ms, refresh copies 35-46 ms, p99
  455-550 ms / 3.6-4.4 shown. A longer rest counts blocks as written longer, so far more is copied.
  Removed. GUARD_HOT=50 and REST=10s both fail the same way: the guard side is not the tail's cost.
- The best configuration's own guard/journal numbers are the lowest of all variants tried; every
  attempt to trade guard faults for copies or to batch the journal worsens the p99.
- `VICTORY_MEMORY_CARD_MB=1500` (from 4000): card 6896/6926 MB and VRAM warnings 1, but the evicted
  title copies made the up-send ranges explode 6,154 -> 50,223 a frame; p99 636-735 ms / 2.7-3.1.
  Keeping the title memory on the card is worth more than the over-budget warnings. Reverted to 4000.
- Build mode A/B (same config, 10 s title samples): release 14.9 MB at 5.0-5.5k draws 92-103 ms
  (median ~96) against the diagnostics 18.3 MB build's 100-118 ms; at 7.5-10.3k both 146-204 ms.
  The diagnostics overhead is 5-10%, not the bottleneck; the diagnostics build stays for the
  framelog measurement (the release build has no `each (0.1 ms)` line).
- `VICTORY_PREFETCH=1` (source: `PrefetchVirtualMemory` on the runs `copy_stale` is about to take):
  moves unchanged (34.9-37.1 ms, 2,464-2,930 faults against 33-34 ms / 2,539) and p99 284.6-299.9 ms
  / 6.7-7.0 shown. The prefetch is issued on the same thread immediately before the copy, too late
  to avoid the faults. The code stays in `shadow.rs`, off unless the switch is set; removed from
  the goal set. A prefetch on a helper thread, ahead of the flush, is the only form that could help.
- Async prefetch (`prefetch_ahead`: a bounded queue, `victory-prefetch` thread below normal,
  `Batch::add` posts every refresh range): moves 31.6 ms (from 33-37) but page faults rose to 3,754
  and p99 519 ms / 3.85 shown (median 131-137 against 104-122). The extra thread and the prefetched
  pages that are copied again cost more than the faults saved. Reverted; the code stays off.

## Rendering artifacts at low frame rates (2026-11-30 evening)

The user reported rainbow/green block noise indoors and green-magenta fringes on thin edges
(railings, plants, posters), plus "under 10 fps when moving".

A/B in the same build and scene:
- FG off, DLSS Quality on, indoor 1.7-5 fps: the rainbow noise and edge fringes are still there.
- FG off and DLSS off (Series S 720p, title's own scaling): the same deck scene is clean, no edge
  fringes (`nodlss-a.png` against `chroma2-a.png`).
So the artifacts are **DLSS temporal upscaling at 5-8 raw fps**, not the wave folding, not the probe
traces, not the texture pool, and not frame generation. The title's frame time is 120-200 ms in
those scenes; DLSS history frames are 130-600 ms apart, so disoccluded surfaces (floor, ceiling,
thin railings) get stale history. `VICTORY_AMBIENT_CHROMA_SCRUB=1` did not help.

The quality contract (DLSS Quality 720->1080, sharpness 0.3, TEXTURE_NO_WAIT=0) keeps DLSS on, so
the artifacts fall away as raw fps rises: at 30 shown (15 raw, 66 ms) the history gap halves against
the current 8 raw. The fps target is the fix; nothing in the config removes them without turning
DLSS off (which the quality contract forbids).

## Copy block size (2026-11-30 19:50)

`Shadow::take` read and compared title memory a 4 KiB page at a time: 62 MB in 34 ms, about 15,500
`copy_mapped` calls. `VICTORY_COPY_BLOCK_KB=64` (source: `copy_block()`) merges contiguous pages:
moves 30.7-32.8 ms (from 33-37), but preparing 94-122 ms and p99 343-347 ms / 5.8 shown over
439+135 frames, against the confirmed config's 257-289 / 6.9-7.8. The moves gain did not reach the
frame; the 64 KiB path also makes a missing page fail a whole block and fall back to piece reads.
Removed from the goal set; the source keeps the switch, defaulting to 4 KiB (the confirmed path).
- `VICTORY_CARD_STEPS_JOIN=4096` (from 1024): p99 289.1-289.2 ms / 6.92 shown over 957+574 frames,
  identical to the 1024 range (257-289); preparing 106 ms and refresh copies 35 ms were slightly
  higher. No gain; 1024 kept.

## Release build with a runtime framelog (2026-11-30 20:20)

The frame log was diagnostics-only; `FrameTimes` is now built always and its `add`/`line` run when
`VICTORY_FRAMELOG=1` in a release build (always in diagnostics). Same rendering code, so the picture
the user confirmed is unchanged.

Release 14.9 MB against the diagnostics 18.3 MB build, confirmed config, 8k+:
- preparing 70 ms against 90-110; copies 32-35 ms; median 110-111 ms against 104-122.
- p99 275.7 and 289.8 ms / 6.9-7.25 shown over 863 and 427 frames, against 257-289.
The tail is the same; the median is a little better and the build is the one actually played.
Kept as the run-and-measure build (`VICTORY_FRAMELOG=1` in the goal set); `victory-diag.exe`
stays beside it for the deeper diagnostics.
- `VICTORY_COPY_BLOCK_KB=64` re-tested on the release build: at 5.4k draws preparing 76.5 ms and
  copies 37.1 ms against 69.5 and 32.2 at 4 KiB; at 12.4k preparing 111.6. The 64 KiB block is
  slower on this build too (a missing page fails the block, which falls back to piece reads).
  Removed; the release 4 KiB path stays.

## Disjoint refresh ranges (2026-11-30 20:50) — kept

`Batch::add` unioned a copy's refresh ranges into one `min..max` span; `copystat` counted 49 GB of
checked ranges a frame. `VICTORY_REFRESH_SPLIT=1` keeps each copy's ranges apart (merged only where
they overlap or abut) in a `split` table, and `flush` flattens them into `refreshes` before the same
sift/copy, so the ordering a submission's steps see is unchanged; `flush_one` takes and refreshes a
copy's ranges as before.

Release build, confirmed config, 8k+:
- preparing 61-73 ms against 70-76; copies 30-33 ms.
- p99 261.0 and 265.1 ms / 7.54-7.66 shown over 496 and 281 frames, against 275-305 / 6.55-7.25.
- `split.png` clean (house and yard, no stale-texture artifacts).
Kept: `VICTORY_REFRESH_SPLIT=1` in the goal set. This is the first source change in this run that
moved the 1% low without touching the picture.

Same-build, same-opening A/B at 8k+ (release, 260 s window each):
| run | frames | p99 | shown | median | preparing | copies |
|---|---|---|---|---|---|---|
| split=0 | 185 | 435.5 ms | 4.59 | 119.2 | 75.1 | 36.6 |
| split=1 | 471 | 266.5 ms | 7.50 | 113.9 | 66.5 | 27.1 |
The split is better on every figure; kept. Cross-scene runs range 265-362 ms, scene-driven.
- `VICTORY_SEND_JOIN=256` (source: `joined_gap` for the card's dirty ranges, merging runs up to 256
  bytes apart): preparing 75.1 ms and p99 304.8 ms / 6.56 shown (159 frames) against the split
  baseline's 66.5 / 266.5 / 7.50. The gap bytes copied and compared cost more than the fewer ranges
  save. Removed; the source keeps the switch, default 0.
