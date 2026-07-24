# Provenance

This repository is a **hard copy**, not a GitHub fork, of:

https://github.com/VFPX/CodePlex

taken at upstream commit `ab789218253a879f8073289d5d9f2fab9a6ae487` (2016-09-20)
and committed here as a single clean snapshot with no inherited commit history.

## What this is

`VFPX/CodePlex` is a git mirror of the old **VFPX** project — the Visual FoxPro
community's shared workspace on Microsoft's now-defunct CodePlex hosting
(shut down 2017). It bundles:

- Microsoft's own historical FoxPro tooling source, under `VFP9/Tools/XSource`
  and `VFP9/Ffc` (Foundation Classes)
- ~25 real community tool projects: ParallelFox, CodeAnalyst, TableDesignerX,
  gdiplusx, vfp2c32, SubFox, ThemedTitleBar, FoxBin2Prg, FoxUnit, FoxTabs,
  Outlook2003Bar, and others

This is genuine FoxPro/VFP source — `.prg` (programs), `.vcx`/`.vct`/`.vca`
(visual class libraries), `.scx`/`.sct`/`.sca` (screens/forms), `.frx`
(reports), `.h` (headers) — not toy demos. It is, however, an assemblage of
many small/medium tool projects bundled into one tree rather than a single
cohesive application.

Frozen since the CodePlex shutdown — this is a dead/historical snapshot, not
an actively maintained project. There is no newer version to track.

## A filesystem note worth knowing if you re-clone this

The upstream repo has path case-collisions (e.g. `CodeAnalyst/main.prg` vs
`codeanalyst/main.prg` as distinct git blobs). A checkout on a case-*insensitive*
filesystem (default macOS, Windows) silently drops one of every colliding
pair with no warning. This snapshot was taken on a case-sensitive volume
specifically to capture the full tree — confirmed 462 `.prg` files here vs.
367 on a normal case-insensitive checkout of the same commit.

## Why a hard copy instead of a fork

This repo exists as a **test/eval corpus** — real-world FoxPro/VFP code used
to benchmark code-intelligence tooling. Not tied to any one consumer; any
tool needing a labeled FoxPro corpus can use it. A GitHub fork would carry
CodePlex-era history forward and stay linked in GitHub's fork network,
neither of which is wanted for a corpus repo that should stay small and
self-contained.

## License / redistribution

**Mixed, per-subproject** — this is an assemblage, not a single-license
project:
- `VFP9/Tools/XSource` and `VFP9/Ffc` (the Microsoft-authored portions): the
  Microsoft Permissive License (Ms-PL), per `XSource_EULA.txt` in the
  original tree.
- Community tool subprojects (ParallelFox, CodeAnalyst, gdiplusx, etc.):
  each carries its own terms individually, generally permissive; check the
  specific subproject's own license text/comments before reusing code from
  it outside a test-corpus context.
- No single blanket LICENSE file covers the whole tree.

## Updating

There's nothing to track or merge — the CodePlex project this mirrors is
defunct. If a mistake is found in this snapshot, re-clone
`https://github.com/VFPX/CodePlex` fresh (on a case-sensitive filesystem —
see above) and replace this repo's contents wholesale.
