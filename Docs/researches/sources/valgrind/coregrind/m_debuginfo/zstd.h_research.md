# Research: sources/valgrind/coregrind/m_debuginfo/zstd.h

## Purpose

`zstd.h` is the embedded public API header for Zstandard 1.5.7 as carried under Valgrind's `coregrind/m_debuginfo` area. It declares the compression and decompression interfaces used to process in-memory Zstandard frames, streaming frames, dictionaries, and advanced static-link-only operations. In this repository subset it is a contract header: it does not implement compression logic, but it defines the ABI, opaque context types, parameter enums, constants, and caller obligations that the corresponding zstd implementation must satisfy.

The header has two visible layers. The first layer is the stable public API guarded by `ZSTD_H_235446`, suitable for normal linking. The second layer is enabled only when `ZSTD_STATIC_LINKING_ONLY` is defined and exposes experimental, deprecated, and low-level APIs guarded by `ZSTD_H_ZSTD_STATIC_LINKING_ONLY`.

## Important APIs and Data Structures

- Version and constants: `ZSTD_VERSION_MAJOR`, `ZSTD_VERSION_MINOR`, `ZSTD_VERSION_RELEASE`, `ZSTD_VERSION_NUMBER`, `ZSTD_VERSION_STRING`, `ZSTD_MAGICNUMBER`, `ZSTD_MAGIC_DICTIONARY`, skippable-frame magic constants, `ZSTD_BLOCKSIZE_MAX`, and content-size sentinel values `ZSTD_CONTENTSIZE_UNKNOWN` and `ZSTD_CONTENTSIZE_ERROR`.
- Symbol and compiler attributes: `ZSTDLIB_VISIBLE`, `ZSTDLIB_HIDDEN`, `ZSTDLIB_API`, `ZSTDLIB_STATIC_API`, and `ZSTD_DEPRECATED(message)` control exported symbols, static-only symbol visibility, import/export behavior, and deprecation warnings.
- One-shot compression/decompression: `ZSTD_compress()`, `ZSTD_decompress()`, `ZSTD_compressBound()`, `ZSTD_COMPRESSBOUND()`, `ZSTD_getFrameContentSize()`, `ZSTD_findFrameCompressedSize()`, and obsolete `ZSTD_getDecompressedSize()`.
- Error helpers: `ZSTD_isError()`, `ZSTD_getErrorCode()`, and `ZSTD_getErrorName()` connect size-returning APIs to `ZSTD_ErrorCode` from `zstd_errors.h`.
- Opaque state objects: `ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_CStream`, `ZSTD_DStream`, `ZSTD_CDict`, `ZSTD_DDict`, `ZSTD_CCtx_params`, and `ZSTD_threadPool`. Contexts are explicitly created/freed, reusable, and not shared across simultaneous operations unless documented as read-only dictionary state.
- Advanced compression parameters: `ZSTD_strategy`, `ZSTD_cParameter`, `ZSTD_bounds`, `ZSTD_cParam_getBounds()`, `ZSTD_CCtx_setParameter()`, `ZSTD_CCtx_setPledgedSrcSize()`, `ZSTD_CCtx_reset()`, and `ZSTD_compress2()`. Important parameter groups include compression level, window/hash/chain/search logs, minimum match, target length, strategy, target compressed block size, long-distance matching, frame flags, and multithreaded compression settings.
- Advanced decompression parameters: `ZSTD_dParameter`, `ZSTD_dParam_getBounds()`, `ZSTD_DCtx_setParameter()`, and `ZSTD_DCtx_reset()`, primarily controlling maximum accepted streaming window size in the stable API.
- Streaming structures: `ZSTD_inBuffer` and `ZSTD_outBuffer` hold buffer pointers, sizes, and mutable positions. `ZSTD_EndDirective` drives compression flow through `ZSTD_e_continue`, `ZSTD_e_flush`, and `ZSTD_e_end`.
- Streaming APIs: `ZSTD_createCStream()`, `ZSTD_freeCStream()`, `ZSTD_compressStream2()`, `ZSTD_CStreamInSize()`, `ZSTD_CStreamOutSize()`, legacy `ZSTD_initCStream()`, `ZSTD_compressStream()`, `ZSTD_flushStream()`, `ZSTD_endStream()`, plus decompression counterparts `ZSTD_createDStream()`, `ZSTD_freeDStream()`, `ZSTD_initDStream()`, `ZSTD_decompressStream()`, `ZSTD_DStreamInSize()`, and `ZSTD_DStreamOutSize()`.
- Dictionary APIs: simple one-shot dictionary calls `ZSTD_compress_usingDict()` and `ZSTD_decompress_usingDict()`, digested dictionary creation/free/use via `ZSTD_createCDict()`, `ZSTD_freeCDict()`, `ZSTD_compress_usingCDict()`, `ZSTD_createDDict()`, `ZSTD_freeDDict()`, `ZSTD_decompress_usingDDict()`, dictionary ID helpers, and sticky dictionary/prefix APIs such as `ZSTD_CCtx_loadDictionary()`, `ZSTD_CCtx_refCDict()`, `ZSTD_CCtx_refPrefix()`, `ZSTD_DCtx_loadDictionary()`, `ZSTD_DCtx_refDDict()`, and `ZSTD_DCtx_refPrefix()`.
- Memory observability: `ZSTD_sizeof_*()` reports current object memory use for contexts, streams, and dictionaries.
- Static-link-only types and APIs: frame header introspection via `ZSTD_FrameHeader`, sequence APIs via `ZSTD_Sequence`, compression parameter structs `ZSTD_compressionParameters`, `ZSTD_frameParameters`, `ZSTD_parameters`, dictionary load/content enums, format enums, custom allocation `ZSTD_customMem`, memory estimators and static initializers, advanced dictionary creation, thread pool sharing, experimental parameters, sequence producer callbacks, buffer-less streaming, and deprecated raw block APIs.

## Control Flow

One-shot compression starts with a destination buffer sized by `ZSTD_compressBound()` or `ZSTD_COMPRESSBOUND()`, then calls `ZSTD_compress()` or `ZSTD_compressCCtx()`. Returned `size_t` values must be checked with `ZSTD_isError()` before being treated as byte counts. Decompression mirrors this flow with `ZSTD_getFrameContentSize()` or an application size limit to size the output buffer, followed by `ZSTD_decompress()` or `ZSTD_decompressDCtx()`.

Explicit-context compression allocates a `ZSTD_CCtx`, optionally pushes sticky parameters with `ZSTD_CCtx_setParameter()`, optionally pledges source size with `ZSTD_CCtx_setPledgedSrcSize()`, and then calls `ZSTD_compress2()` or streaming APIs. `ZSTD_CCtx_reset()` controls whether only the current session, only parameters, or both are reset. `ZSTD_compressCCtx()` intentionally ignores advanced sticky parameters and resets behavior to a level-only operation.

Streaming compression uses a `ZSTD_CStream` aliasing `ZSTD_CCtx`. The caller repeatedly passes `ZSTD_inBuffer` and `ZSTD_outBuffer` to `ZSTD_compressStream2()`. `ZSTD_e_continue` consumes input, `ZSTD_e_flush` drains internal buffers without closing the frame, and `ZSTD_e_end` writes the frame epilogue. A nonzero non-error return means more flushing is required; the caller must continue until the return reaches zero before changing operations or starting a new frame.

Streaming decompression uses a `ZSTD_DStream` aliasing `ZSTD_DCtx`. After `ZSTD_initDStream()` or equivalent reset, the caller repeatedly invokes `ZSTD_decompressStream()`. Buffer positions determine whether input remains or output filled. Return zero means a frame is completely decoded and flushed; a positive value is a hint for more decoding or flushing; an error leaves the stream state undefined until reset.

Dictionary flow depends on reuse. For a single use, callers load raw dictionary bytes directly into context-based operations. For repeated operations, they create `ZSTD_CDict` or `ZSTD_DDict` once and reference those digested objects. Sticky dictionary references remain active across frames until reset or replaced, while prefixes are documented as single-use and discarded at frame end.

The static-link-only path extends control flow into frame scanning, memory planning, custom allocation, sequence-level compression, external sequence production, and deprecated buffer-less/block APIs. Most of these functions carry stronger preconditions around exact input sizes, buffer lifetime, context state, and compile/link mode.

## Dependencies

- Includes `<stddef.h>` for `size_t`.
- Includes `"zstd_errors.h"` for `ZSTD_ErrorCode` and error string declarations.
- Includes `<limits.h>` only when `ZSTD_STATIC_LINKING_ONLY` is active and the static-only section has not already been included, because experimental bounds use `INT_MAX`.
- Uses compiler/platform macros such as `__cplusplus`, `__GNUC__`, `__clang__`, `__MINGW32__`, `_MSC_VER`, `ZSTD_DLL_EXPORT`, `ZSTD_DLL_IMPORT`, `ZSTDLIB_VISIBILITY`, `ZSTD_DISABLE_DEPRECATE_WARNINGS`, and `ZSTD_STATIC_LINKING_ONLY`.
- References external documentation and implementation concepts in comments, such as Zstandard frame format, dictionaries, sequence parsing, multithreading, and legacy support. Those are not defined in this header.
- Requires corresponding zstd implementation objects at link time for every `ZSTDLIB_API` or `ZSTDLIB_STATIC_API` declaration used by consumers.

## Integration Points

Within Valgrind's debuginfo subtree, this header is the consumer-facing declaration point for zstd support. Code that needs to decode or inspect compressed debug sections can include this header for frame-size discovery, one-shot decompression, streaming decompression, dictionary handling, and error reporting.

The stable integration path should include the header normally and use `ZSTD_decompress()`, `ZSTD_getFrameContentSize()`, `ZSTD_findFrameCompressedSize()`, `ZSTD_isError()`, and context APIs as needed. Advanced integration that defines `ZSTD_STATIC_LINKING_ONLY` gains access to header parsing and memory-bound APIs such as `ZSTD_getFrameHeader()`, `ZSTD_decompressBound()`, and `ZSTD_DCtx_setMaxWindowSize()`, but must link statically to an implementation compiled with compatible prototypes.

The header is C++ friendly through `extern "C"` guards. It also exposes DLL import/export annotations for platforms that build zstd as a shared library, though the static-only section explicitly warns against use with dynamic linking.

## Risks

- Many functions return byte counts and errors through `size_t`; failing to call `ZSTD_isError()` can convert an error code into a huge apparent size.
- `ZSTD_getFrameContentSize()` may return `ZSTD_CONTENTSIZE_UNKNOWN`; callers must not allocate blindly and should switch to streaming or enforce explicit limits.
- Header-reported decompressed size and window size are untrusted input. The comments warn that malicious data can spoof these values, so consumers must bound allocations.
- Contexts are reusable but not generally thread-safe for concurrent operations. The documented pattern is one context or stream per thread, while digested dictionaries are read-only and can be shared.
- Sticky parameters, dictionaries, and prefixes create stateful behavior. Failing to reset contexts can unexpectedly reuse parameters or dictionaries across frames.
- Some APIs deliberately ignore sticky parameters, especially `ZSTD_compressCCtx()`, which may surprise callers mixing simple and advanced APIs.
- Static-link-only declarations are unstable and explicitly not safe for dynamic linking. Their signatures, enum values, and behavior can change.
- By-reference dictionary and prefix APIs require source buffers to outlive compression/decompression and remain unmodified. Violating that can cause corruption.
- Streaming calls can return before consuming all input or flushing all output. Callers must inspect and preserve `pos` fields until the operation is complete.
- Deprecated buffer-less and block-level APIs are documented as harder to use and less tested, with removal risk and strict history/contiguity constraints.

## Test and Build Signals

- A consumer compile should verify that including `zstd.h` alone exposes the stable API and includes `zstd_errors.h` successfully.
- A static-link-only compile path should define `ZSTD_STATIC_LINKING_ONLY` before including the header and validate that experimental declarations compile with the implementation being linked.
- Basic runtime smoke tests should compress a buffer with `ZSTD_compress()`, check the result with `ZSTD_isError()`, recover the content size with `ZSTD_getFrameContentSize()`, and round-trip with `ZSTD_decompress()`.
- Streaming tests should exercise `ZSTD_compressStream2()` with all three `ZSTD_EndDirective` values and `ZSTD_decompressStream()` with partial input/output buffers, verifying position updates and final zero returns.
- Error-path tests should feed invalid frame bytes, too-small destination buffers, too-small source headers, and excessive window-size frames, then confirm errors are detected through `ZSTD_isError()` and named by `ZSTD_getErrorName()`.
- Dictionary tests should cover raw dictionary use, digested `CDict`/`DDict` reuse, dictionary ID extraction, and reset behavior that clears or preserves sticky dictionary state as documented.
- Build warnings from `ZSTD_DEPRECATED()` are expected when deprecated APIs are compiled without `ZSTD_DISABLE_DEPRECATE_WARNINGS`; this is a useful signal that callers are depending on legacy surfaces.
