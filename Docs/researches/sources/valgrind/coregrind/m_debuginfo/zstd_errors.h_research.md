# Research: sources/valgrind/coregrind/m_debuginfo/zstd_errors.h

## Purpose

`zstd_errors.h` declares the public error-code vocabulary used by the embedded Zstandard API. It provides the `ZSTD_ErrorCode` enum and `ZSTD_getErrorString()` helper that allow callers and higher-level wrappers to classify failures returned by zstd functions.

The file is intentionally small and standalone. `zstd.h` includes it so size-returning APIs can expose `ZSTD_getErrorCode()` and callers can compare errors against symbolic names rather than hard-coded numeric values.

## Important APIs and Data Structures

- Include guard: `ZSTD_ERRORS_H_398273423` prevents duplicate declarations.
- C++ integration: `extern "C"` preserves C linkage for C++ consumers.
- Visibility macros: `ZSTDERRORLIB_VISIBLE`, `ZSTDERRORLIB_HIDDEN`, and `ZSTDERRORLIB_API` mirror the main zstd header's visibility pattern. They honor legacy `ZSTDERRORLIB_VISIBILITY`, GCC visibility attributes, MinGW exclusions, and `ZSTD_DLL_EXPORT`/`ZSTD_DLL_IMPORT`.
- `ZSTD_ErrorCode`: enum of symbolic error categories. Stable codes below 100 include generic failure, unknown prefix, unsupported version or frame parameters, too-large window, corruption/checksum/literals failures, dictionary failures, unsupported or out-of-bound parameters, table/match constraints, wrong stage or missing init, memory/workspace failures, destination/source size problems, null destination buffer, and no-forward-progress states.
- Unstable enum values: entries at 100 and above are explicitly marked not stable, including frame index, seekable I/O, wrong source/destination buffer, sequence producer failure, invalid external sequences, and `ZSTD_error_maxCode`.
- `ZSTD_getErrorString(ZSTD_ErrorCode code)`: returns a readable string for a symbolic error code and is documented as equivalent in purpose to `ZSTD_getErrorName()` but accepts the enum type directly.

## Control Flow

The normal error flow starts in APIs declared by `zstd.h` that return `size_t`. A caller checks the result with `ZSTD_isError()`, converts it to `ZSTD_ErrorCode` with `ZSTD_getErrorCode()`, and may then pass that code to `ZSTD_getErrorString()` for a readable description. For APIs that already expose or store a `ZSTD_ErrorCode`, `ZSTD_getErrorString()` can be called directly.

The enum itself has no executable control flow, but its grouping indicates how the implementation can report failures: input identification errors, unsupported format or parameter errors, corruption errors, dictionary errors, resource errors, buffer sizing errors, and progress/state errors.

## Dependencies

- This header has no standard-library includes.
- It depends only on preprocessor/compiler/platform macros for symbol visibility and DLL import/export behavior.
- It is consumed by `zstd.h`, which relies on `ZSTD_ErrorCode` for `ZSTD_getErrorCode()`.
- Implementations must provide `ZSTD_getErrorString()` with C ABI-compatible linkage.

## Integration Points

Any code handling zstd failures should include either `zstd.h` or this header and compare against `ZSTD_ErrorCode` names. The comments specifically warn that numeric enum values are pinned only since v1.3.1, and only values below 100 are considered stable, so integrations should rely on symbolic constants rather than numeric literals.

For dynamic/shared builds, `ZSTDERRORLIB_API` controls whether `ZSTD_getErrorString()` is imported, exported, or default-visible. For static or embedded builds, it resolves to a normal visible declaration unless overridden by visibility macros.

## Risks

- Numeric enum values are not a safe compatibility contract for older libraries, and values at or above 100 are explicitly unstable.
- `ZSTD_error_maxCode` is a sentinel and must not be used directly; comments state it can change.
- The header notes that using the full error list is intended for static linking only and dynamic linking is not officially supported for that purpose. `ZSTD_isError()` remains the safest compatibility check across versions.
- Consumers that switch exhaustively over every enum value can become brittle when unstable codes are removed or changed.
- If the implementation and header versions diverge, readable strings and exact enum mappings may not align for less-stable codes.

## Test and Build Signals

- A compile smoke test should include `zstd_errors.h` from both C and C++ translation units and confirm linkage remains C-compatible.
- A visibility/build test should compile with and without `ZSTD_DLL_EXPORT` or `ZSTD_DLL_IMPORT` to ensure `ZSTDERRORLIB_API` expands without syntax errors on the target compiler.
- Runtime tests should trigger representative zstd errors through APIs in `zstd.h`, convert them with `ZSTD_getErrorCode()`, and verify `ZSTD_getErrorString()` returns a non-null readable string.
- Compatibility tests should avoid asserting unstable numeric values. Assertions should prefer stable symbolic names below 100 or use `ZSTD_isError()` for general failure detection.
