# Research: sources/mold/third-party/zstd/lib/zstd.h

Source group: `group-007447-0458aa7b6c34`
Grouped report: `Docs/researches/groups/group-007447-0458aa7b6c34_research.md`

## `sources/mold/third-party/zstd/lib/zstd.h`
Purpose: primary public C API for bundled zstd, spanning stable one-shot, context-based, streaming, dictionary, and large static-link-only experimental/advanced interfaces. It is both an ABI contract and a behavior/specification document for callers.

Important symbols/configuration:
- Export/deprecation macros: `ZSTDLIB_API`, `ZSTDLIB_STATIC_API`, `ZSTD_DEPRECATED`, `ZSTD_STATIC_LINKING_ONLY`.
- Versioning/constants: `ZSTD_VERSION_*`, `ZSTD_VERSION_STRING`, `ZSTD_CLEVEL_DEFAULT`, magic numbers, `ZSTD_BLOCKSIZE_MAX`.
- Stable entry points: `ZSTD_compress()`, `ZSTD_decompress()`, `ZSTD_*Ctx` lifecycle and one-shot APIs, streaming APIs, dictionary APIs, error helpers.
- Sticky parameter model: `ZSTD_CCtx_setParameter()`, `ZSTD_DCtx_setParameter()`, `ZSTD_CCtx_reset()`, `ZSTD_DCtx_reset()`.
- Large enum surfaces: `ZSTD_cParameter`, `ZSTD_dParameter`, `ZSTD_strategy`, `ZSTD_ResetDirective`, plus experimental aliases mapped onto placeholder enum values.
- Static-only area exposes ABI-sensitive internals: frame header parsing, memory estimation, static workspace init, thread-pool hookup, sequence producer API, legacy/buffer-less/block APIs, experimental params.

Dependencies:
- Standard: `<stddef.h>`, and `<limits.h>` for static-link-only bounds.
- Internal: `zstd_errors.h` for `ZSTD_ErrorCode`.
- C++ compatibility via `extern "C"`.

Integration role:
- Everything embedding zstd in `mold` depends on this header for compile-time API/ABI shape.
- The header separates stable dynamic-linkable API from unstable static-only API; this matters for third-party consumers and packaging choices.
- It also documents behavioral contracts used by CLI/program code: frame size discovery, streaming state transitions, dictionary lifetime rules, MT parameter constraints.

Risks:
- Very large API surface with many deprecated and experimental entry points increases misuse risk.
- Experimental params are intentionally unstable; enum numeric values above stable ranges should not be persisted or relied on.
- Many APIs have strict lifetime/state preconditions: referenced dictionaries/prefixes must outlive use; contexts after certain errors are undefined until reset.
- Security-sensitive knobs exist but are opt-in or mode-specific: untrusted decompressed size, large windows, raw prefix/dictionary handling, checksum skipping, stable buffer flags.
- ABI consumers must respect static vs dynamic linking boundary; using static-only declarations against shared lib builds is explicitly unsafe.

Study notes:
- Read in layers: stable simple API, explicit contexts, advanced sticky params, streaming, dictionaries, then static-only/experimental section.
- The compression model revolves around `CCtx` parameterization; `compressCCtx()` intentionally ignores advanced sticky params while `compress2()` honors them.
- Decompression has a similar split, but streaming/window limits matter more for memory defense.
- Sequence-producer and sequence-compression APIs are specialized extension points with explicit correctness requirements and notable current limitations.
