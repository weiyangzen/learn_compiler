# Research: sources/mold/third-party/zstd/lib/common/zstd_trace.h

Source group: `group-007436-9b9891c7eb32`
Grouped report: `Docs/researches/groups/group-007436-9b9891c7eb32_research.md`

## `sources/mold/third-party/zstd/lib/common/zstd_trace.h`
Purpose: optional tracing ABI for observing compression/decompression calls without hard-linking tracing code into every build.

Important symbols/configuration:
- Weak-symbol detection via `ZSTD_HAVE_WEAK_SYMBOLS`, enabled only on conservative GNUC+ELF architectures and explicitly disabled on Apple/Windows/Cygwin/AIX.
- `ZSTD_TRACE` defaults to `ZSTD_HAVE_WEAK_SYMBOLS` unless overridden.
- `ZSTD_WEAK_ATTR` decorates trace hooks.
- Trace payload:
  - `ZSTD_Trace` with version, streaming flag, dictionary metadata, sizes, resolved params, and context pointers.
  - `ZSTD_TraceCtx` opaque nonzero token returned by begin hooks.
- Hooks:
  - `ZSTD_trace_compress_begin/end`
  - `ZSTD_trace_decompress_begin/end`

Dependencies:
- Only `<stddef.h>` directly, plus forward declarations of `ZSTD_CCtx_s`, `ZSTD_DCtx_s`, `ZSTD_CCtx_params_s`.

Integration role:
- Enables out-of-line observability with minimal overhead when unsupported.
- `zstd_internal.h` conditionally includes it and otherwise sets `ZSTD_TRACE` to `0`, so core code can compile against a uniform switch.

Risks:
- ABI stability is intentionally version-gated only by the first `version` field; consumers must verify before interpreting later fields.
- Weak-symbol behavior is platform/toolchain-sensitive.
- Pointer-bearing trace structs are useful for correlation but can expose implementation details to instrumentation.

Study notes:
- This is an observability seam, not core compression logic.
- The design goal is “optional hooks with no hard dependency”; weak symbols are the key mechanism to understand.
