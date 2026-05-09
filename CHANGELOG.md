# VmdlExtractor — Changelog

## v5.3.1 — Multipose AnimAddLayer strip (in-match flipped-body fix)

### Bug fix

Fixes systematic in-match body/limb flipping during run+turn for heroes that
use Source 2 multipose turn sequences (notably **Shadow Fiend Arcana**, but the
same VRF defect also affects Pudge, Crystal Maiden, Lina, base Shadow Fiend,
and other 7.28c+ heroes whose ASEQ contains a `m_bMulti=1` `turns` /
`turns_arcana` sequence).

Symptom (before the fix):

- T-pose looks correct in ModelDoc preview ✓
- Run animation in **profile preview** plays cleanly ✓
- Run animation **in match** (where AnimGraph2 fires turn overlays) shows
  torso, shoulders, arms, and head facing in different directions ✗

### Root cause

ValveResourceFormat (VRF) cannot reconstruct Source 2 multipose blend graphs
from compiled `.vmdl_c`. For each ASEQ entry flagged `m_bMulti=1` (e.g.
`turns_arcana` for SFA, `turns` for old heroes), VRF emits a plain `AnimFile`
node pointing at a `.dmx` whose contents are a verbatim copy of the first
`@…_lookFrame_0.dmx` — a single non-zero turn pose, **not** a true multipose
blend.

Run-style sequences in the same `.vmdl` keep their original
`AnimAddLayer { anim_name = "<multi>" }` references. When ModelDoc compiles
the file, the engine treats the additive layer as a one-frame full-pose
overlay and adds that "first lookFrame" rotation onto every run frame in
match → systematic body distortion.

The bug stays invisible in the loadout/profile preview because that view
plays activities raw, without AnimGraph2 overlays.

### Fix

`InjectActivityModifierFields` now reads `m_bMulti` alongside `m_bLegacyDelta`
from each ASEQ sequence's `m_flags`. After the existing inject pass,
`StripMultiposeAddLayers` removes every
`{ _class = "AnimAddLayer" anim_name = "<multi>" }` (and the
`AnimAddPoseLayer` / `AnimAddWorldSpaceLayer` variants) whose target is in
the multipose set. Run plays cleanly without the broken overlay.

Trade-off: characters lose the small body-lean compensation while turning at
run speed. The lean is sourced from the broken multipose anyway, so removing
it is strictly better than the visible body flip.

### CLI

- **`--keep-multipose-layers`** *(new, opt-in)* — disable the strip and
  preserve `AnimAddLayer` references to multipose sequences. Use only if a
  specific model is verified to need the broken overlay (none observed in
  Dota 2 7.28c+ heroes).

### Reverted experiments (so the v5.3.1 source is clean)

- `StripSkeletonBlock` / `--strip-skeleton` / `--keep-skeleton` removed.
  Stripping the explicit `Skeleton {}` block from the `.vmdl` source did
  not change in-match behaviour and was inconclusive.
- The `delta=true` patch is back to its v5.3.0 scope: only ASEQ-flagged
  names (`turns_arcana`). The brief experiment that propagated `delta=true`
  to `@`-prefixed helpers (`@turns_arcana`, `@turns_arcana_lookFrame_*`) was
  reverted because Valve's ASEQ has `m_bLegacyDelta=0` on those entries.

### Verified models (no regression on 7.28c-era heroes)

| Model                              | `.vmdl` size | Multipose strips | Notes                       |
| ---------------------------------- | -----------: | ---------------: | --------------------------- |
| `shadow_fiend_arcana.vmdl_c` (new) |    147 741 B |     10 (`turns_arcana`) | Original repro case  |
| `shadow_fiend.vmdl_c`              |    139 808 B |     10 (`turns`)        | 7.28c base SF       |
| `pudge.vmdl_c`                     |    454 602 B |     19 (`turns`)        | 7.28c-style hero    |
| `crystal_maiden.vmdl_c`            |    260 071 B |      3 (`turns`)        | 7.28c-style hero    |
| `lina.vmdl_c`                      |    105 969 B |      2 (`turns`)        | 7.28c-style hero    |
| `sniper.vmdl_c`                    |    206 289 B |      0                  | No multipose; no-op |

The strip is deterministic and triggered only when `m_bMulti=1` sequences
exist in the source `.vmdl_c`'s ASEQ block. Models that do not declare any
multipose sequence are byte-identical to v5.3.0 output.

### Build

Self-contained Windows x64 single-file executable, .NET 10:

```
publish\VmdlExtractor-v5.3.1-win-x64.zip   ≈ 37.9 MB
└── VmdlExtractor.exe                       (single-file, AOT runtime)
└── blake3_dotnet.dll
└── libSkiaSharp.dll
└── spirv-cross.dll
└── TinyEXRNative.dll
```
