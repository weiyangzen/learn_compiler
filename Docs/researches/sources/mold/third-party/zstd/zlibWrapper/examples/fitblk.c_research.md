# Research: sources/mold/third-party/zstd/zlibWrapper/examples/fitblk.c

Source group: `group-007455-a76e74455861`
Grouped report: `Docs/researches/groups/group-007455-a76e74455861_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/examples/fitblk.c`
Purpose: wrapper-adapted version of Mark Adler’s `fitblk` tool, which estimates how much input can be compressed to fit a target output block size using repeated compress/decompress/recompress passes.

Important symbols/configuration:
- Core tunables: `RAWLEN`, `EXCESS`, `MARGIN`.
- Main helpers: `partcompress()` fills an output budget from `stdin`; `recompress()` inflates then deflates to refine the fit.
- Wrapper modifications:
  - includes `zstd_zlibwrapper.h`;
  - disables actual `stdout` block emission;
  - switches `partcompress()` to use `Z_SYNC_FLUSH` instead of original `Z_NO_FLUSH`;
  - prints zlib/zstd version info and debug counters (`LOG_FITBLK` hooks plus some unconditional `printf`s).

Dependencies:
- zlib-compatible wrapper APIs for `deflate*`/`inflate*`.
- Standard I/O; no external helper modules.

Integration role:
- Stress-tests repeated deflate/inflate reset behavior and buffering assumptions through the wrapper.
- Likely used as a functional demo more than a production utility, especially since output writing is disabled.

Risks:
- Changing the first-pass flush mode to `Z_SYNC_FLUSH` materially changes compression/block-boundary behavior; the original fitting assumptions may no longer hold exactly.
- Disabled `stdout` writes mean success only reports sizing, not usable compressed output.
- Debug printing alters the tool from a quiet filter into an instrumented test utility.

Study notes:
- Read alongside `fitblk_original.c`; wrapper deltas are intentionally minimal but semantically important.
- The algorithm depends on deflate stream structure details, so it is a good canary for zlib-compatibility mismatches.
