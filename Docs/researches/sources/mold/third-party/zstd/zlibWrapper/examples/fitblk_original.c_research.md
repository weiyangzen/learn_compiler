# Research: sources/mold/third-party/zstd/zlibWrapper/examples/fitblk_original.c

Source group: `group-007455-a76e74455861`
Grouped report: `Docs/researches/groups/group-007455-a76e74455861_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/examples/fitblk_original.c`
Purpose: original public-domain `fitblk` sample for plain zlib, preserving the canonical three-pass block-fitting algorithm.

Important symbols/configuration:
- Same core helper split: `partcompress()`, `recompress()`, `EXCESS`, `MARGIN`.
- Uses `Z_NO_FLUSH` for the initial pass and writes the final block to `stdout`, making it a real filter utility.

Dependencies:
- Plain `zlib.h`, stdio/stdlib/assert.

Integration role:
- Baseline/reference for the adapted wrapper variant.
- Documents the intended algorithmic assumptions before wrapper-specific changes.

Risks:
- None unusual within sample-code context, but it depends on zlib stream behavior closely; any backend emulation differences will surface quickly.
- Uses asserts for internal invariants and exits on failures, so not hardened.

Study notes:
- The wrapper version’s changes to flushing and output suppression are easiest to understand by diffing against this file.
- The comments are the best explanation of the sizing algorithm; they remain relevant to the adapted copy.
