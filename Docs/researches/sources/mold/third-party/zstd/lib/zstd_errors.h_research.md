# Research: sources/mold/third-party/zstd/lib/zstd_errors.h

Source group: `group-007447-0458aa7b6c34`
Grouped report: `Docs/researches/groups/group-007447-0458aa7b6c34_research.md`

## `sources/mold/third-party/zstd/lib/zstd_errors.h`
Purpose: declares zstd error-code enum and the minimal error-string API shared by the main header.

Important symbols/configuration:
- Visibility/export macros parallel `zstd.h`: `ZSTDERRORLIB_API`, `ZSTDERRORLIB_VISIBLE`.
- `ZSTD_ErrorCode` enumerates stable low-numbered codes and explicitly marks higher values as unstable.
- `ZSTD_getErrorString()` converts enum codes to text.

Dependencies:
- No standard includes; standalone aside from C/C++ linkage handling.
- Consumed by `zstd.h` and any code that wants symbolic error comparison.

Integration role:
- Defines the canonical symbolic error namespace used by `ZSTD_getErrorCode()` in `zstd.h`.
- Helps keep error handling ABI-stable enough for callers comparing known failures.

Risks:
- Comments explicitly warn that numeric values before v1.3.1 were not pinned; even now, only values `< 100` are considered stable.
- Header says this API should be used with static linking only; consumers depending on numeric stability across arbitrary shared-library versions are exposed.
- `ZSTD_error_maxCode` is sentinel-like and must not be treated as fixed.

Study notes:
- Prefer symbolic enum comparisons, not hard-coded integers.
- Stable categories cover format/header issues, corruption, dictionary failures, parameter misuse, workspace/memory problems, and progress/buffer exhaustion.
- Higher codes reveal newer/advanced features in the bundled zstd version, e.g. external sequence producer failures.
