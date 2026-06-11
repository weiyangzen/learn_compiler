# Research: sources/mold/third-party/zstd/contrib/pzstd/Options.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/Options.h`
- Purpose: declaration of pzstd runtime options plus parameter derivation logic.
- Important symbols/deps: `Options` fields capture threading, window cap, compression level, IO targets, overwrite/keep, checksum, verbosity; `determineParameters()` uses `ZSTD_getParams()` and `ZSTD_adjustCParams()`. Enables `ZSTD_STATIC_LINKING_ONLY` and disables deprecation warnings around `zstd.h`.
- Risks/study notes: `determineParameters()` zeroes `contentSizeFlag`, meaning pzstd deliberately omits known content size in output frames. `maxWindowLog` clamps parameters after level selection, which can materially change compression behavior.
