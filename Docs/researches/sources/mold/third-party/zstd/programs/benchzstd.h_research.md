# Research: sources/mold/third-party/zstd/programs/benchzstd.h

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/benchzstd.h`
- Purpose: public interface for the benchmark subsystem.
- Important symbols/configuration: `BMK_benchResult_t` carries compressed size, compression speed, decompression speed, and compression-memory estimate; `VARIANT_ERROR_RESULT` wraps results in `BMK_benchOutcome_t`; `BMK_mode_t` selects compress/decompress coverage; `BMK_advancedParams_t` exposes benchmarking duration, block partitioning, worker count, LDM controls, literal compression mode, and row match finder.
- Dependencies: includes static-linking-only zstd declarations for `ZSTD_compressionParameters` and `ZSTD_ParamSwitch_e`.
- Integration role: defines the ABI between the CLI/front-end code and `benchzstd.c`, especially the advanced benchmark entrypoints `BMK_benchFilesAdvanced()` and `BMK_benchMemAdvanced()`.
- Risks: comments and enum values are slightly inconsistent in places (`BMK_mode_t` comment says `1: compress only 2: decode only`, but enum names are `decodeOnly=1`, `compressOnly=2`); callers must honor the tagged-result contract before dereferencing results.
- Study notes: the header makes clear that benchmark code is intended for CLI-style consumers but still exposes a reasonably structured API for embedding in parameter search tools.
