# Research: sources/mold/third-party/zstd/lib/common/zstd_common.c

Source group: `group-007436-9b9891c7eb32`
Grouped report: `Docs/researches/groups/group-007436-9b9891c7eb32_research.md`

## `sources/mold/third-party/zstd/lib/common/zstd_common.c`
Purpose: tiny public-facing bridge for zstd version reporting and error handling. It exposes stable API symbols that wrap internal error machinery.

Important symbols/configuration:
- `ZSTD_versionNumber()`, `ZSTD_versionString()` return compile-time constants from included headers.
- `ZSTD_isError()`, `ZSTD_getErrorName()`, `ZSTD_getErrorCode()`, `ZSTD_getErrorString()` forward to `ERR_*`.
- `#undef ZSTD_isError` matters because `zstd_internal.h` maps it to an inline/internal alias; this file reinstates an exported symbol for external callers.
- `ZSTD_DEPS_NEED_MALLOC` is defined before includes, so dependency plumbing may expose malloc-related shims even though this file itself only wraps APIs.

Dependencies:
- `error_private.h` for `ERR_*`.
- `zstd_internal.h` for version macros/types and the prior `ZSTD_isError` macro definition.

Integration role:
- Sits at the ABI boundary for common utility functions shared by the embedded zstd copy inside `mold`.
- Keeps public API stable while letting internals use macro/inlined error checks.

Risks:
- Minimal logic here; main risk is ABI mismatch if headers and compiled objects disagree on version/error enum definitions.
- Macro/export duality around `ZSTD_isError` is easy to miss during refactors.

Study notes:
- Treat this as the canonical example of zstd’s pattern: internal macros for performance, separate C TU for exported symbols.
- If tracing public API exposure, this file is one of the entry points to inspect first.
