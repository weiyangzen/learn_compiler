# Research: sources/valgrind/coregrind/m_debuginfo/zstddeclib.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5214c745d9c4_0001: lines 1-5935
- chunk_0a17559efdac_0002: lines 5936-12499
- chunk_010e81b28820_0003: lines 12500-19120
- chunk_363dd26f44a0_0004: lines 19121-22223

## Synthesized Findings

### chunk_5214c745d9c4_0001 lines 1-5935

# Chunk Research: chunk_5214c745d9c4_0001

Source path: `sources/valgrind/coregrind/m_debuginfo/zstddeclib.c`
Line range: 1-5935

## Scope and Role

This chunk is the opening portion of Valgrind's single-file Zstandard decompressor amalgamation. It covers the file/license prologue, Valgrind-specific dependency substitution, zstd portability/compiler/memory primitives, error handling, FSE and HUF public declarations, bitstream primitives, FSE normalized-count parsing, Huffman weight parsing, FSE decompression table construction and decode loops, CPU feature probing, and the beginning of the public/static `zstd.h` API declarations.

The chunk is not a complete decompressor. It establishes low-level infrastructure and declares the public decompression/compression-facing API, but the actual ZSTD frame/block decoder, dictionary objects, XXH checksum code, and most public function bodies are later in the file. The chunk ends at line 5935 immediately after the `ZSTD_compressSequences()` declaration and at the start of the documentation for `ZSTD_compressSequencesAndLiterals()`.

## Visible APIs and Entry Points

- Amalgamation/configuration entry points:
  - Bakes in `DEBUGLEVEL 0`, `MEM_MODULE`, `XXH_NAMESPACE ZSTD_`, `XXH_PRIVATE_API`, `XXH_INLINE_ALL`, `ZSTD_LEGACY_SUPPORT 0`, `ZSTD_STRIP_ERROR_STRINGS`, `ZSTD_TRACE 0`, and `ZSTD_DISABLE_ASM 1`.
  - Replaces standard memory routines with Valgrind core wrappers: `ZSTD_memcpy`, `ZSTD_memmove`, `ZSTD_memset`, and `ZSTD_free` map to `VG_(...)` APIs from `pub_core_basics.h`, `pub_core_mallocfree.h`, and `pub_core_libcbase.h`.
- Debug and error APIs:
  - `g_debuglevel`, `RAWLOG`, `DEBUGLOG`, `DEBUG_STATIC_ASSERT`, `ERR_isError`, `ERR_getErrorCode`, `ERR_getErrorName`, `ERR_getErrorString`, `RETURN_ERROR_IF`, `RETURN_ERROR`, `FORWARD_IF_ERROR`.
  - Public error helpers declared or defined here include `ZSTD_getErrorString`, `FSE_isError`, `FSE_getErrorName`, `HUF_isError`, and `HUF_getErrorName`.
- Memory/compiler primitives:
  - Type aliases `BYTE`, `U8`, `S8`, `U16`, `S16`, `U32`, `S32`, `U64`, `S64`.
  - Endian/unaligned I/O helpers `MEM_read*`, `MEM_write*`, `MEM_readLE*`, `MEM_writeLE*`, `MEM_readBE*`, `MEM_writeBE*`, `MEM_swap*`, `MEM_32bits`, `MEM_64bits`, `MEM_isLittleEndian`, `MEM_check`.
  - Compiler/portability helpers for inlining, target attributes, BMI2 dispatch, sanitizer annotations, prefetch, vectorization disablement, fallthrough, alignment, pointer-overflow-safe helpers, and maybe-null pointer addition.
- Bit and bitstream APIs:
  - Bit utilities `ZSTD_countTrailingZeros32`, `ZSTD_countLeadingZeros32`, `ZSTD_countTrailingZeros64`, `ZSTD_countLeadingZeros64`, `ZSTD_NbCommonBytes`, `ZSTD_highbit32`, and rotate-right helpers.
  - `BIT_CStream_t`/`BIT_DStream_t` and helpers `BIT_initCStream`, `BIT_addBits`, `BIT_addBitsFast`, `BIT_flushBits`, `BIT_flushBitsFast`, `BIT_closeCStream`, `BIT_initDStream`, `BIT_lookBits`, `BIT_lookBitsFast`, `BIT_skipBits`, `BIT_readBits`, `BIT_readBitsFast`, `BIT_reloadDStream`, `BIT_reloadDStreamFast`, and `BIT_endOfDStream`.
- FSE APIs and implementation:
  - Public declarations for `FSE_versionNumber`, `FSE_compressBound`, `FSE_readNCount`, `FSE_readNCount_bmi2`, `FSE_buildDTable_wksp`, and `FSE_decompress_wksp_bmi2`, plus many compression-side declarations retained by the upstream header.
  - Inline state APIs `FSE_initCState`, `FSE_initCState2`, `FSE_encodeSymbol`, `FSE_flushCState`, `FSE_initDState`, `FSE_peekSymbol`, `FSE_updateState`, `FSE_decodeSymbol`, `FSE_decodeSymbolFast`, and `FSE_endOfDState`.
  - Implemented decompression path includes `FSE_readNCount_body`, BMI2/default wrappers, `FSE_buildDTable_internal`, `FSE_decompress_usingDTable_generic`, and `FSE_decompress_wksp_body`.
- HUF APIs and partial implementation:
  - Header declarations for Huffman compression/decompression table sizes, `HUF_CElt`, `HUF_DTable`, repeat modes, flags, table readers, decoder selection, and 1X/4X decompression entry points.
  - Implemented here: `HUF_readStats`, `HUF_readStats_body`, default/BMI2 wrappers, and `HUF_readStats_wksp`.
- ZSTD public/static declarations:
  - Version/magic/block constants and public prototypes for one-shot compression/decompression, frame-size helpers, error helpers, contexts, streaming compression/decompression, dictionaries, dictionary IDs, prefix APIs, and memory-size queries.
  - Static-linking-only declarations begin here: frame header constants, parameter bounds, compression/frame parameter structs, dictionary/content enums, frame header APIs, decompression margin APIs, sequence structs, sequence bounds, sequence generation/merge, and `ZSTD_compressSequences()`.

## Control Flow

- Startup configuration is compile-time. The top of the file defines amalgamation flags before inlining upstream zstd modules. Those flags disable legacy and assembly paths, strip descriptive error strings, and route libc-like operations through Valgrind wrappers.
- Error propagation uses `size_t` sentinel values. `ERROR(name)` encodes `ZSTD_error_*` as a negative `size_t`; `ERR_isError()` identifies values above `ERROR(maxCode)`, and `CHECK_F`/`RETURN_ERROR_IF` short-circuit callers.
- Memory access flows through `MEM_*` helpers:
  - Compile-time selection prefers GCC's `aligned(1)` unaligned type trick when available, otherwise direct unaligned access or `ZSTD_memcpy`.
  - Higher-level little/big-endian readers conditionally byteswap based on `MEM_isLittleEndian()`.
- Bitstream compression writes forward into `BIT_CStream_t` by staging low bits in `bitContainer`, flushing whole bytes, then appending a 1-bit end marker in `BIT_closeCStream`.
- Bitstream decompression reads backward:
  - `BIT_initDStream()` seeds a register from the end of the source buffer and validates the end marker.
  - `BIT_readBits()` extracts bits from the current register and advances `bitsConsumed`.
  - `BIT_reloadDStream()` moves the source pointer backward, with distinct statuses for fully refilled, end-of-buffer, completed, and overflow.
- FSE normalized-count parsing:
  - `FSE_readNCount_body()` handles short headers by copying into an 8-byte local buffer and recursively using the normal parser.
  - It decodes tableLog, then iterates symbols, handling repeated zero runs, variable-width count codes, threshold updates, and consistency checks on `remaining`, `charnum`, and `bitCount`.
  - `FSE_readNCount_bmi2()` dispatches to BMI2-specialized code only when dynamic BMI2 support is enabled and requested.
- Huffman weight parsing:
  - `HUF_readStats_body()` accepts either a direct packed nibble header (`iSize >= 128`) or an FSE-compressed weight header.
  - It computes rank statistics, total weight, implied final symbol weight, tableLog, and tree validity constraints before returning consumed header bytes.
- FSE decompression:
  - `FSE_decompress_wksp_body()` reads normalized counts, validates `tableLog <= maxLog`, lays out the DTable inside caller-provided workspace, then calls `FSE_buildDTable_internal()`.
  - `FSE_buildDTable_internal()` initializes low-probability symbols, spreads symbols across the table with either a fast two-stage spread path or a high-threshold-aware path, then computes each decode cell's `nbBits` and `newState`.
  - `FSE_decompress_usingDTable_generic()` initializes two FSE states from the bitstream, decodes four symbols per main-loop iteration when possible, then finishes with a slower tail path.
- CPU feature flow:
  - `ZSTD_cpuid()` collects x86 CPUID feature registers using MSVC intrinsics or inline assembly variants, including special handling for PIC `ebx` preservation.
  - Macro-generated predicates such as `ZSTD_cpuid_bmi2()` expose feature tests to later dispatch code.
- API declaration flow:
  - `zstd.h` is inlined with `ZSTD_STATIC_LINKING_ONLY`, so both stable public API and experimental static-only API declarations are visible, even though many compression declarations are irrelevant or unimplemented in this decompressor-only build.

## State and Data Model

- Global state in this chunk is minimal:
  - `int g_debuglevel = DEBUGLEVEL` exists for debug logging but is effectively static release-mode state with `DEBUGLEVEL 0`.
  - `BIT_mask[]` is a static lookup table for masks up to 31 bits.
- Error state is represented entirely as encoded `size_t` return values and the `ZSTD_ErrorCode` enum. With `ZSTD_STRIP_ERROR_STRINGS`, `ERR_getErrorString()` always returns a stripped placeholder instead of per-code strings.
- Bitstream state:
  - `BIT_CStream_t` holds a write accumulator, bit position, start/current/end pointers.
  - `BIT_DStream_t` holds a read accumulator, consumed-bit count, current pointer, start pointer, and lower safe-load limit.
- FSE state:
  - Compression state (`FSE_CState_t`, `FSE_symbolCompressionTransform`) is declared/partially implemented because headers are shared, but this decompressor chunk primarily consumes decode state.
  - Decode state uses `FSE_DTableHeader` followed by a table of `FSE_decode_t { newState, symbol, nbBits }`.
  - `FSE_DState_t` stores the current state index and a pointer to the decode table.
  - `FSE_DecompressWksp` stores normalized counts before the DTable and secondary scratch area are overlaid in caller workspace.
- HUF state:
  - `HUF_CElt` is opaque and `HUF_DTable` is `U32`.
  - `HUF_readStats_body()` fills `huffWeight[]`, `rankStats[]`, `nbSymbolsPtr`, and `tableLogPtr`; actual DTable construction is declared but implemented later.
- ZSTD API state:
  - `ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_CDict`, and `ZSTD_DDict` are opaque in this chunk.
  - Streaming state is represented externally by `ZSTD_inBuffer` and `ZSTD_outBuffer` `{ pointer, size, pos }`.
  - Frame metadata uses `ZSTD_FrameHeader`, carrying content size, window size, block size, frame type, header size, dict ID, checksum flag, and reserved fields.
  - Experimental sequence state uses `ZSTD_Sequence` with literal length, match length, offset, and a currently mostly unused repcode field.

## Dependencies

- Valgrind core integration is visible at the top through `pub_core_basics.h`, `pub_core_mallocfree.h`, and `pub_core_libcbase.h`; these provide the `VG_(memcpy)`, `VG_(memmove)`, `VG_(memset)`, and `VG_(free)` hooks used instead of libc allocation/string APIs.
- Standard/compiler dependencies include `<stddef.h>`, `<stdint.h>` or fallback integer definitions, `<limits.h>`, selected intrinsics headers, CPUID inline assembly, sanitizer interface declarations, and compiler attributes.
- Upstream zstd modules inlined in this chunk include portions of `zstd_deps.h`, `debug.c/h`, `mem.h`, `compiler.h`, `portability_macros.h`, `error_private.h/c`, `zstd_errors.h`, `fse.h`, `huf.h`, `bits.h`, `bitstream.h`, `entropy_common.c`, `fse_decompress.c`, `zstd_common.c`, `cpu.h`, and `zstd.h`.
- Later chunks must supply implementations for most `ZSTD_*` public functions declared here, HUF DTable readers and decompressors, frame/block decompression logic, dictionaries, checksums, and any remaining common helpers.
- The visible decompression helpers depend heavily on internal macros and constants defined in the same chunk: `FSE_MAX_SYMBOL_VALUE`, `FSE_MAX_TABLELOG`, `FSE_TABLESTEP`, `HUF_TABLELOG_MAX`, `HUF_flags_bmi2`, `STREAM_ACCUMULATOR_MIN`, `DYNAMIC_BMI2`, `STATIC_BMI2`, and endian/memory helpers.

## Risks and Invariants

- The file is generated/amalgamated. Manual edits risk diverging from upstream zstd source and combine-script assumptions, especially around include-order-sensitive macros like `_GNU_SOURCE`, `MEM_MODULE`, `ZSTD_STATIC_LINKING_ONLY`, and `ZSTD_DISABLE_ASM`.
- Valgrind replaces memory functions but only `ZSTD_free` is defined in this range; allocation behavior and any absent `ZSTD_malloc` usage must be checked in later chunks.
- `MEM_FORCE_MEMORY_ACCESS==1` uses GCC `aligned(1)` typedefs for unaligned loads/stores. This is intentional for speed but nontrivial for strict-aliasing and portability analysis.
- Several helpers deliberately rely on pointer overflow or unsafe bit extraction and suppress sanitizer complaints. The decompressor's pointer arithmetic must preserve those invariants or UBSAN/ASAN behavior can change.
- Bitstream APIs have unsafe variants (`BIT_addBitsFast`, `BIT_readBitsFast`, `BIT_reloadDStreamFast`) with preconditions enforced mainly by asserts. Release builds can produce corrupted output or out-of-range state if callers violate those preconditions.
- `BIT_initDStream()` treats missing end markers as corruption/generic errors. Any caller that passes a non-exact bitstream size will fail or decode wrong symbols.
- `FSE_readNCount_body()` has dense bit manipulation and carefully avoids over-reading near `iend`. Off-by-one changes around `iend-7`, `iend-4`, `bitCount`, or zero-repeat handling are high risk.
- `FSE_buildDTable_internal()` overlays multiple scratch structures inside `workSpace`. Its workspace-size formulas, alignment assumptions, and `sizeof(FSE_DecompressWksp) % sizeof(FSE_DTable)` assertion are required for safe table placement.
- FSE fast mode is valid only when no symbol has probability above 50 percent. `FSE_buildDTable_internal()` clears `fastMode` for large normalized counts; using the fast decoder without this check is unsafe.
- `HUF_readStats_body()` requires the implied last weight to be a clean power-of-two remainder and requires rank-1 counts to be even and at least 2. These checks enforce a valid prefix tree.
- The CPUID inline assembly has platform-specific register preservation paths. Changes here can break PIC builds or clobber reserved registers on x86.
- Because `ZSTD_STRIP_ERROR_STRINGS` is enabled, diagnostics from `ZSTD_getErrorName()`/`ERR_getErrorString()` are intentionally low information. Debugging tooling should rely on error codes, not strings.
- Public zstd compression declarations are visible even though this file is named and configured as a decompressor amalgamation. Linkage expectations must be confirmed against later chunks before assuming all declared compression APIs are available.

## Unresolved Cross-Chunk References

- The chunk ends at line 5935 in the static-only API section just before the documentation and prototype for `ZSTD_compressSequencesAndLiterals()`. The rest of that declaration and subsequent experimental API declarations continue in the next chunk.
- Most stable `ZSTD_*` APIs declared here are not implemented in this range, including `ZSTD_decompress`, `ZSTD_getFrameContentSize`, `ZSTD_findFrameCompressedSize`, `ZSTD_createDCtx`, `ZSTD_freeDCtx`, `ZSTD_decompressDCtx`, streaming decompression, dictionary APIs, frame-header parsing, and decompression-margin helpers.
- Compression-side declarations (`ZSTD_compress*`, `ZSTD_CCtx*`, `ZSTD_CDict*`, sequence compression APIs, and advanced compression parameters) need later chunks to determine whether this decompressor amalgamation provides stubs, omitted implementations, or full code retained from upstream.
- HUF decode-table construction and data decompression are only declared here: `HUF_readDTableX1_wksp`, `HUF_readDTableX2_wksp`, `HUF_decompress1X*_wksp`, `HUF_decompress4X_*`, and `HUF_selectDecoder` require later chunks.
- ZSTD frame/block state machines, literal/sequence decoding, dictionary format parsing, repeat offsets, checksum handling, skippable frame handling, and memory context layout are outside this chunk.
- The XXH namespace is configured at the top, but actual xxHash implementation and checksum use are not visible in lines 1-5935.
- `ZSTD_cpuid()` predicates are defined here, but their consumers for BMI2/HUF/FSE/ZSTD dispatch appear later.


### chunk_0a17559efdac_0002 lines 5936-12499

# Chunk Research: chunk_0a17559efdac_0002

Source path: `sources/valgrind/coregrind/m_debuginfo/zstddeclib.c`
Line range: 5936-12499

## Scope

This chunk spans the tail of the inlined `zstd.h` static/experimental API declarations and the beginning-to-middle of the inlined `xxhash.h` public API plus implementation. It starts inside the documentation block for `ZSTD_compressSequencesAndLiterals()`, includes the rest of `ZSTD_H_ZSTD_STATIC_LINKING_ONLY`, then switches through `FSE_STATIC_LINKING_ONLY`, skipped `fse.h`/`huf.h` markers, and begins the `xxhash.h` inline implementation. The range ends inside the XXH3 SSE2 vector accumulate helper, so the XXH3 implementation is not complete in this chunk.

Most zstd content here is declarations, typedefs, comments, and experimental parameter aliases. The executable code in this range belongs primarily to xxHash: memory helpers, endian/load helpers, XXH32/XXH64 one-shot and streaming implementations, canonical conversions, and the first part of XXH3 short/mid/long-input support and SIMD helper selection.

## APIs And Data Defined

- Zstd static APIs declared here include `ZSTD_compressSequencesAndLiterals()`, skippable-frame helpers, memory-size estimators, static context/dictionary initializers, custom-memory creation APIs, thread-pool APIs, CDict/DDict advanced constructors, advanced compression/decompression setters, deprecated streaming APIs, buffer-less streaming APIs, raw block APIs, and block-level sequence producer registration.
- Zstd experimental compression parameter macros map public names to `ZSTD_c_experimentalParam*`, including rsyncable mode, format selection, max-window behavior, dictionary attachment, literal compression mode, source-size hint, dedicated dictionary search, stable input/output buffers, sequence block delimiters, sequence validation, block splitters, row match finder, deterministic prefix behavior, CDict prefetch, external sequence producer fallback, max block size, and repcode resolution.
- Zstd experimental decompression parameter macros map public names to `ZSTD_d_experimentalParam*`, including format, stable output buffer, checksum-ignore behavior, multiple DDict references, Huffman assembly disable, and max block size.
- `ZSTD_customMem` and allocator/free function pointer typedefs are declared, with `ZSTD_defaultCMem` initialized to `{ NULL, NULL, NULL }`.
- `ZSTD_frameProgression` is defined for compression progress accounting, with ingested/consumed/produced/flushed counters and multithreaded job/worker fields.
- `ZSTD_sequenceProducer_F` and `ZSTD_SEQUENCE_PRODUCER_ERROR` define the block-level external sequence producer callback contract.
- The xxHash public API declared here covers `XXH_versionNumber()`, XXH32/XXH64 one-shot hashing, streaming state create/free/copy/reset/update/digest calls, canonical big-endian conversions, XXH3 64-bit and 128-bit one-shot variants, XXH3 streaming reset/update/digest variants, `XXH128_*` comparison/canonical helpers, and static-link-only XXH3 secret generation and with-secret-and-seed APIs.
- Static-link-only xxHash state layouts are exposed for `struct XXH32_state_s`, `struct XXH64_state_s`, and `struct XXH3_state_s`. The comments explicitly warn callers not to access these fields directly and note the XXH3 64-byte alignment requirement.
- xxHash implementation data includes prime constants for XXH32 and XXH64, `PRIME_MX1`, `PRIME_MX2`, the 192-byte aligned default XXH3 secret `XXH3_kSecret`, vector-selection constants, alignment constants, prefetch settings, and numerous compiler/attribute/tuning macros.
- Valgrind-local adaptation is visible in the xxHash implementation: allocation, free, copy, and zeroing use `VG_(malloc)`, `VG_(free)`, `VG_(memcpy)`, and `VG_(memset)` rather than raw libc calls.

## Control Flow

The zstd portion has no function bodies in this chunk. Its control-flow content is contractual documentation: callers configure contexts, dictionaries, streaming sessions, or sequence producer callbacks through declared APIs, and implementations elsewhere perform the actual compression/decompression behavior.

The xxHash implementation contains concrete hashing flow:

- Memory access helpers select between packed/direct/`memcpy`/byteshift reads based on `XXH_FORCE_MEMORY_ACCESS`, target endianness, and alignment checks.
- `XXH32()` optionally delegates to streaming mode for size-optimized builds, otherwise selects aligned or unaligned input handling and calls `XXH32_endian_align()`.
- `XXH32_endian_align()` initializes four lanes for inputs at least 16 bytes, loops over 16-byte stripes with `XXH32_round()`, combines lanes, adds length, and finalizes remaining bytes through `XXH32_finalize()`.
- `XXH32_update()` maintains incremental state by filling a 16-byte temporary buffer, consuming full stripes into four accumulators, and saving any tail bytes. `XXH32_digest()` derives the final hash without mutating the state.
- `XXH64()` mirrors the XXH32 structure with 32-byte stripes, four 64-bit accumulators, `XXH64_round()`, `XXH64_mergeRound()`, `XXH64_finalize()`, and streaming state update/digest functions.
- XXH3 setup detects compiler features and vector backends, then implements short-key paths for lengths 0-16, 17-128, and 129-240 using secret-derived bit flips, folded 64x128 multiplies, and avalanche stages.
- XXH3 long-key support begins here by defining stripe size, accumulator count, prefetching, `XXH3_ACCUMULATE_TEMPLATE`, `XXH_writeLE64()`, vector-specific accumulate/scramble/custom-secret helpers for AVX512 and AVX2, and the start of the SSE2 accumulate helper.

## State And Data Effects

- Zstd declarations operate on externally allocated or library-created `ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_CDict`, `ZSTD_DDict`, `ZSTD_CCtx_params`, and stream aliases. This chunk declares the state-manipulating APIs but does not implement their mutations.
- Zstd static initialization APIs place objects in caller-provided aligned workspaces. Their documented state invariant is that zstd will not resize or allocate when using static buffers.
- Zstd by-reference dictionary/prefix APIs create lifetime dependencies on caller-owned buffers. The referenced dictionary or prefix must outlive the compression/decompression operation.
- Zstd experimental stable-buffer parameters shift state ownership to caller-owned input or output buffers; violation of pointer/size/immutability constraints is documented as an error or data corruption risk.
- External sequence producer registration stores a callback and opaque user state in a compression context or parameter object until advanced parameters are reset.
- XXH32 and XXH64 streaming state tracks total length, accumulator lanes, buffered tail bytes, and temporary buffers. Update mutates these fields; digest reads them without consuming buffered data.
- XXH3 streaming state layout includes aligned accumulators, internal/custom secret buffers, a 256-byte input buffer, stripe counters, total length, seed, secret limits, and an optional external secret pointer.
- `XXH3_kSecret` is immutable shared data used by default and seeded XXH3 paths. Custom secret generation writes into caller-provided buffers outside this chunk's complete implementation.
- SIMD XXH3 helpers mutate accumulator arrays in place and expect accumulator alignment matching the selected backend: 64 bytes for AVX512, 32 for AVX2, and 16 for SSE2.

## Dependencies

- All zstd declarations depend on types, enums, error conventions, and macros defined earlier in the inlined `zstd.h`, including `ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_CDict`, `ZSTD_DDict`, `ZSTD_CCtx_params`, `ZSTD_Sequence`, `ZSTD_parameters`, `ZSTD_compressionParameters`, `ZSTD_frameParameters`, `ZSTD_cParameter`, `ZSTD_dParameter`, `ZSTD_EndDirective`, and the experimental parameter enum values.
- The zstd declarations in this chunk depend on implementation bodies later or elsewhere in `zstddeclib.c`; this range provides API contracts but not the compressor/decompressor algorithms.
- The transition after `zstd.h` sets `FSE_STATIC_LINKING_ONLY`, skips `fse.h` and `huf.h`, then starts `xxhash.h`. Later zstd code depends on xxHash symbols for checksum/hash functionality.
- xxHash public type selection depends on C/C++ standard macros and platform headers such as `<stdint.h>`, `<stddef.h>`, `<limits.h>`, and, in the implementation section, `<string.h>` and `<stdlib.h>`.
- The implementation uses Valgrind allocator and memory wrappers: `VG_(malloc)`, `VG_(free)`, `VG_(memcpy)`, and `VG_(memset)`, which must be provided by Valgrind's surrounding build environment.
- Architecture-specific code depends on compiler-defined feature macros and intrinsic headers: ARM SVE/NEON, AVX512, AVX2, SSE2, VSX/ZVector, MSVC intrinsics, GCC/Clang attributes, and optional x86 dispatch macros.
- The chunk relies on neighboring xxHash implementation code after line 12499 to finish SSE2, scalar/vector XXH3 long-input processing, public XXH3 functions, streaming XXH3 functions, and canonical 128-bit helpers.

## Risks And Invariants

- Zstd APIs here include many deprecated, experimental, static-link-only, or explicitly unstable declarations. External users should not treat their ABI or semantics as stable unless the comments say so.
- Several zstd APIs transfer buffer lifetime requirements to callers. By-reference dictionaries, prefixes, external sequence producer state, and stable input/output buffers can produce use-after-free, stale-read, or data-corruption failures if their documented lifetimes are violated.
- `ZSTD_compressSequencesAndLiterals()` trusts sequences when validation is disabled and requires exact consistency among literals, sequence lengths, and decompressed size. The comment identifies checksum incompatibility and incompressible-block failure as expected limitations.
- Sequence producer fallback, validation, long-distance matching incompatibility, dictionary/history limitations, and multithreading restrictions are controlled by parameters declared here but enforced elsewhere. These cross-parameter interactions are easy to misconfigure.
- Static workspace APIs require 8-byte alignment and sufficient sizes derived from matching estimate functions. Wrong estimates or alignment failures return null/error rather than reallocating.
- xxHash is non-cryptographic. The chunk documents known seed-dependent XXH3 multicollision considerations for 17-240 byte inputs and warns that unseeded hashes are not attack-resistant.
- `XXH_FORCE_MEMORY_ACCESS` modes 1 and 2 trade portability for speed and can rely on implementation-defined or undefined behavior on targets without safe unaligned access. The default in this Valgrind build can select GCC packed-aligned access.
- Hash functions assume non-null input for nonzero lengths. They assert `len == 0` when `input == NULL`; in release configurations those assertions may not protect misuse.
- XXH3 state alignment is a hard invariant. Heap allocation must use `XXH3_createState()` or another properly aligned mechanism; ordinary `malloc()` is explicitly called out as insufficient for the exposed struct.
- SIMD helper correctness depends on compile-time vector selection, accumulator alignment, secret size, and target-specific intrinsic semantics. The VSX/ZVector and NEON code contains compatibility workarounds for compiler and endian differences.
- This chunk ends mid-function-family. Any audit of XXH3 behavior must join this report with the following chunk before drawing conclusions about complete long-input hashing behavior.

## Unresolved Cross-Chunk References

- The documentation block for `ZSTD_compressSequencesAndLiterals()` begins before line 5936. This chunk contains its tail and declaration but not the full preceding context.
- Foundational zstd type/enum definitions and stable API declarations are before this range.
- Implementations for all zstd APIs declared in this range are outside this chunk.
- The inlined `fse.h` and `huf.h` bodies are skipped at this point, so any FSE/HUF static-link-only declarations or implementations are not visible here.
- The `xxhash.h` implementation continues after line 12499. The range stops inside `XXH3_accumulate_512_sse2()`, before the remaining SSE2 helper body, scalar/NEON/VSX/SVE helpers, long-input finalization, public XXH3 function bodies, streaming XXH3 implementation, and closing include guards.
- Several macros used in this chunk, such as `VG_`, `ZSTDLIB_STATIC_API`, `ZSTD_DEPRECATED`, `ZSTD_CONTENTSIZE_UNKNOWN`, `ZSTD_BLOCKSIZE_MAX`, and zstd experimental parameter enum values, are defined outside the assigned range.


### chunk_010e81b28820_0003 lines 12500-19120

# Chunk Research: chunk_010e81b28820_0003

Source: `sources/valgrind/coregrind/m_debuginfo/zstddeclib.c`
Line range: 12500-19120

## Scope Overview

This chunk spans four major regions of the amalgamated zstd decoder source:

- The tail and shared body of inlined `xxhash.h`, especially XXH3/XXH128 vector, scalar, one-shot, streaming, canonical, and secret-generation paths.
- Inlined `zstd_trace.h` and common zstd constants/helpers from `zstd_internal.h` and `zstd_common.c`.
- Inlined `decompress/huf_decompress.c`, including Huffman DTable construction, X1/X2 decoders, fast BMI2/ASM-capable 4-stream loops, and public decompression selectors.
- The start of decompression dictionary and frame decompression code, through the beginning of `ZSTD_loadDEntropy()`, which is cut off at the chunk end.

The chunk begins mid-function in an AVX2 XXH3 secret initialization area and ends mid-call inside `ZSTD_loadDEntropy()` while building the literal-length FSE table.

## APIs And Entry Points

XXH3 and XXH128 APIs visible in this chunk:

- `XXH3_64bits()`, `XXH3_64bits_withSecret()`, `XXH3_64bits_withSeed()`, `XXH3_64bits_withSecretandSeed()`.
- Streaming state APIs under `!XXH_NO_STREAM`: `XXH3_createState()`, `XXH3_freeState()`, `XXH3_copyState()`, `XXH3_64bits_reset*()`, `XXH3_64bits_update()`, `XXH3_64bits_digest()`.
- 128-bit APIs: `XXH3_128bits()`, `XXH3_128bits_withSecret()`, `XXH3_128bits_withSeed()`, `XXH3_128bits_withSecretandSeed()`, `XXH128()`.
- 128-bit streaming wrappers reuse the 64-bit reset/update path and provide `XXH3_128bits_digest()`.
- Utility APIs: `XXH128_isEqual()`, `XXH128_cmp()`, `XXH128_canonicalFromHash()`, `XXH128_hashFromCanonical()`, `XXH3_generateSecret()`, `XXH3_generateSecret_fromSeed()`.

Zstd public/common APIs visible:

- Version/error functions: `ZSTD_versionNumber()`, `ZSTD_versionString()`, `ZSTD_isError()`, `ZSTD_getErrorName()`, `ZSTD_getErrorCode()`, `ZSTD_getErrorString()`.
- Huffman APIs: `HUF_readDTableX1_wksp()`, `HUF_readDTableX2_wksp()`, `HUF_decompress1X_DCtx_wksp()`, `HUF_decompress1X_usingDTable()`, `HUF_decompress1X1_DCtx_wksp()`, `HUF_decompress1X2_DCtx_wksp()`, `HUF_decompress4X_usingDTable()`, `HUF_decompress4X_hufOnly_wksp()`, plus internal X1/X2 using-DTable helpers.
- DDict APIs: `ZSTD_createDDict_advanced()`, `ZSTD_createDDict()`, `ZSTD_createDDict_byReference()`, `ZSTD_initStaticDDict()`, `ZSTD_freeDDict()`, `ZSTD_estimateDDictSize()`, `ZSTD_sizeof_DDict()`, `ZSTD_getDictID_fromDDict()`, `ZSTD_DDict_dictContent()`, `ZSTD_DDict_dictSize()`, `ZSTD_copyDDictParameters()`.
- DCtx and frame APIs: `ZSTD_initStaticDCtx()`, `ZSTD_createDCtx_advanced()`, `ZSTD_createDCtx()`, `ZSTD_freeDCtx()`, `ZSTD_copyDCtx()`, `ZSTD_isFrame()`, `ZSTD_isSkippableFrame()`, `ZSTD_frameHeaderSize()`, `ZSTD_getFrameHeader_advanced()`, `ZSTD_getFrameHeader()`, `ZSTD_getFrameContentSize()`, `ZSTD_readSkippableFrame()`, `ZSTD_findDecompressedSize()`, `ZSTD_getDecompressedSize()`, `ZSTD_findFrameCompressedSize()`, `ZSTD_decompressBound()`, `ZSTD_decompressionMargin()`, `ZSTD_insertBlock()`, `ZSTD_decompress_usingDict()`, `ZSTD_decompressDCtx()`, `ZSTD_decompress()`, `ZSTD_nextSrcSizeToDecompress()`, `ZSTD_nextInputType()`, `ZSTD_decompressContinue()`.
- Internal prototypes in this chunk but implemented elsewhere or later include `ZSTD_getcBlockSize()`, `ZSTD_decodeSeqHeaders()`, `ZSTD_decompressBlock_internal()`, `ZSTD_buildFSETable()`, `ZSTD_decompressBlock_deprecated()`, and `ZSTD_checkContinuity()`.

## XXH3 / XXH128 Control Flow And State

The XXH3 section selects an accumulator backend through `XXH_VECTOR` macros. It defines or maps `XXH3_accumulate_512`, `XXH3_accumulate`, `XXH3_scrambleAcc`, and `XXH3_initCustomSecret` to AVX512, AVX2, SSE2, NEON, VSX, SVE, or scalar implementations. `XXH_SIZE_OPT >= 1` forces scalar secret initialization even if vector hashing is enabled.

The visible vector backends implement the same core algorithm:

- Accumulate 64-byte stripes into eight 64-bit lanes.
- Mix input lanes with secret lanes using XOR, 32x32-to-64 multiplication, and adjacent-lane swaps.
- Scramble accumulators after each secret-sized block using a right shift by 47, secret XOR, and multiplication by `XXH_PRIME32_1`.
- Initialize seeded custom secrets by adding/subtracting the seed against the default secret.

The scalar fallback consists of `XXH3_scalarRound()`, `XXH3_accumulate_512_scalar()`, `XXH3_scalarScrambleRound()`, `XXH3_scrambleAcc_scalar()`, and `XXH3_initCustomSecret_scalar()`. NEON and SVE mix scalar helper usage with vector code for architecture-specific performance and lane-count reasons.

Long XXH3 hashing uses `XXH3_hashLong_internal_loop()`: it calculates stripes per block from the secret size, accumulates full blocks, scrambles after each block, processes a partial block, then always processes a final stripe from the end of the input with a shifted secret offset. `XXH3_hashLong_64b_internal()` initializes the accumulator with `XXH3_INIT_ACC`, runs the long loop, and merges lanes using `XXH3_mergeAccs()`. The 128-bit long path does the same but merges the accumulator twice with different secret offsets and length-derived starts.

Short and midsize XXH3 paths route by length:

- 64-bit: `XXH3_64bits_internal()` dispatches to `XXH3_len_0to16_64b()`, `XXH3_len_17to128_64b()`, `XXH3_len_129to240_64b()`, or a long-hash function pointer.
- 128-bit: `XXH3_128bits_internal()` dispatches similarly to 128-bit short/midsize routines or a long 128-bit function pointer.

Streaming XXH3 state is maintained in `XXH3_state_t` fields such as `acc`, `buffer`, `bufferedSize`, `totalLen`, `nbStripesSoFar`, `nbStripesPerBlock`, `secretLimit`, `seed`, `useSeed`, `extSecret`, and `customSecret`. `XXH3_update()` buffers small inputs, completes the internal buffer when needed, consumes stripes with `XXH3_consumeStripes()`, and saves the last stripe for digest catch-up. `XXH3_digest_long()` copies the accumulator before finalizing, so digesting does not mutate streaming state.

## Zstd Common, Trace, And Shared Helpers

The chunk defines optional weak-symbol tracing structures and declarations when `ZSTD_TRACE` is enabled. `ZSTD_DCtx_trace_end()` later emits decompression trace records using `ZSTD_trace_decompress_end()` when tracing is active.

Common zstd constants define block/frame sizes, symbol limits, FSE table logs, default normalized distributions, and base/bit tables used for literal length, match length, and offset decoding. Shared copy helpers include `ZSTD_copy8()`, `ZSTD_copy16()`, `ZSTD_wildcopy()`, and `ZSTD_limitCopy()`. The wildcopy helper deliberately may over-read/write within `WILDCOPY_OVERLENGTH` and has separate behavior for non-overlap versus source-before-destination overlap.

Valgrind-local allocation wrappers appear through `VG_(malloc)`, `VG_(calloc)`, `VG_(free)`, and `VG_(memset)`, replacing ordinary allocation in several places.

## Huffman Decoder Control Flow And State

The Huffman section supports two decoding table formats:

- X1: one symbol per table lookup using `HUF_DEltX1`.
- X2: up to two symbols per table lookup using `HUF_DEltX2`.

`HUF_readDTableX1_wksp()` reads Huffman weights with `HUF_readStats_wksp()`, optionally rescales weights to target the fast table log, sorts symbols by weight, and fills repeated DTable ranges according to weight-derived run length. `HUF_decodeStreamX1()` decodes a bitstream with unrolled decode/reload steps, and the 1-stream and 4-stream X1 decompression bodies validate bitstream end state and output segment boundaries.

`HUF_readDTableX2_wksp()` builds a larger two-symbol table. It reads weights, computes rank starts and rank values, sorts symbols, and calls `HUF_fillDTableX2()` / `HUF_fillDTableX2Level2()` / `HUF_fillDTableX2ForWeight()` to populate first-level and second-level table entries. `HUF_decodeStreamX2()` handles normal and last-symbol decode cases, with special logic to avoid over-consuming when the last lookup represents two symbols but only one output byte remains.

Fast 4-stream decode uses `HUF_DecompressFastArgs` to store four input pointers, output pointers, bit containers, DTable pointer, input lower bound, output end, and stream ends. `HUF_DecompressFastArgs_init()` rejects unsupported conditions such as non-little-endian, 32-bit targets, tiny outputs, short stream lengths, or table logs not equal to `HUF_DECODER_FAST_TABLELOG`. Fast C loops for X1 and X2 copy state into locals, decode in manually unrolled batches, reload by counting trailing zeros, and write final state back to `args`. Optional ASM loop declarations are selected on x86-64 BMI2 when enabled and not disabled by flags.

Decoder selection happens in `HUF_selectDecoder()`, using a static timing table to choose X1 versus X2 based on compressed-to-decompressed size ratio and output size. `HUF_decompress1X_DCtx_wksp()` handles raw-copy and RLE shortcuts before selecting the algorithm. `HUF_decompress4X_hufOnly_wksp()` validates input and dispatches to X1 or X2 4-way table read/decode paths.

## DDict, DCtx, And Frame Decompression Control Flow

`ZSTD_entropyDTables_t` groups FSE decoding tables, a Huffman DTable, repeat offsets, and workspace. `ZSTD_DCtx_s` is defined in full, including entropy pointers, entropy tables, workspace, frame parameters, checksum state, dictionary references, streaming buffers, literal buffers, tracing context, BMI2 flag, and multi-DDict hash set state.

`ZSTD_DDict_s` owns or references dictionary content, stores parsed entropy tables, dictionary ID, and allocator metadata. `ZSTD_initDDict_internal()` either references or copies dictionary bytes, initializes the Huffman table header, then calls `ZSTD_loadEntropy_intoDDict()` to parse entropy when the dictionary is a full zstd dictionary. `ZSTD_copyDDictParameters()` transfers dictionary history and entropy pointers into a `ZSTD_DCtx`.

Multiple DDict support uses open addressing in `ZSTD_DDictHashSet`. `ZSTD_DDictHashSet_getIndex()` hashes dict IDs with `XXH64`; insertion replaces existing entries with the same dict ID or probes forward; expansion doubles table size and rehashes entries. `ZSTD_DCtx_selectFrameDDict()` selects a matching DDict after frame header decode when multiple dictionary references are enabled.

DCtx initialization resets default parameters, clears dictionary/streaming state, optionally records BMI2 support, and sets frame decompression defaults. Heap DCtx allocation uses `VG_(malloc)`; static DCtx requires 8-byte alignment and enough workspace. `ZSTD_freeDCtx()` rejects static contexts, frees local dictionaries, input buffer, legacy context when compiled, hash set, and the context itself.

Frame parsing starts with magic/skippable checks and header-size calculation. `ZSTD_getFrameHeader_advanced()` supports normal and magicless zstd formats, skippable frames, dictionary IDs, checksum flags, single-segment frames, window descriptors, and content-size fields. `ZSTD_decodeFrameHeader()` stores decoded frame parameters into `dctx`, selects a frame-specific DDict if configured, checks dictionary ID unless fuzzing mode disables it, and initializes checksum state when needed.

Frame-size helpers iterate over blocks with `ZSTD_getcBlockSize()` to compute compressed size, decompressed bound, decompression margin, or total decompressed size across concatenated frames and skippable frames.

`ZSTD_decompressFrame()` decodes one frame: parse frame header, optionally shrink max block size, loop through blocks, dispatch compressed blocks to `ZSTD_decompressBlock_internal()`, raw blocks to `ZSTD_copyRawBlock()`, and RLE blocks to `ZSTD_setRleBlock()`, update checksum, enforce declared frame content size, verify checksum, emit trace end, and advance caller source pointers. `ZSTD_decompressMultiFrame()` handles legacy frames when compiled, skips skippable frames, initializes dictionary or DDict state per frame, checks continuity, and repeatedly calls `ZSTD_decompressFrame()`.

The advanced synchronous streaming API uses `dctx->stage`, `dctx->expected`, `dctx->bType`, `dctx->rleSize`, `processedCSize`, and `decodedSize`. `ZSTD_decompressContinue()` is a state machine over frame header size, frame header decode, block header decode, block body decode, checksum check, skippable header, and skip-frame stages. It allows partial raw-block input via `ZSTD_nextSrcSizeToDecompressWithInputSize()` but compressed and RLE blocks are not streamable within the block.

## Dependencies

Visible dependencies within or referenced by this chunk include:

- XXH helpers and constants from earlier in `xxhash.h`: `XXH3_kSecret`, `XXH_readLE*`, `XXH_writeLE64`, `XXH3_mul128_fold64`, `XXH_mult64to128`, `XXH3_avalanche`, `XXH64_avalanche`, `XXH_xorshift64`, prime constants, alignment macros, vector typedefs, and target-attribute macros.
- SIMD/platform intrinsics for AVX2, SSE2, NEON/WASM SIMD128, VSX, SVE, AArch64 inline assembly, and optional x86 BMI2/ASM fast Huffman loops.
- Bitstream and memory helpers: `BIT_DStream_t`, `BIT_initDStream()`, `BIT_reloadDStream()`, `BIT_reloadDStreamFast()`, `BIT_lookBitsFast()`, `BIT_skipBits()`, `BIT_endOfDStream()`, `MEM_read*`, `MEM_write*`, `MEM_isLittleEndian()`, `MEM_32bits()`, `ZSTD_countTrailingZeros64()`.
- Entropy parsing/building: `HUF_readStats_wksp()`, `FSE_readNCount()`, `ZSTD_buildFSETable()`.
- Zstd frame/block functions: `ZSTD_getcBlockSize()`, `ZSTD_decompressBlock_internal()`, `ZSTD_decompressBegin_usingDict()`, `ZSTD_decompressBegin_usingDDict()`, `ZSTD_checkContinuity()`.
- Error/reporting macros: `ERROR()`, `RETURN_ERROR()`, `RETURN_ERROR_IF()`, `FORWARD_IF_ERROR()`, `CHECK_F()`, `ERR_isError()`, `ERR_getErrorName()`, `ERR_getErrorCode()`, `ERR_getErrorString()`.
- Valgrind allocation/memory wrappers: `VG_(malloc)`, `VG_(calloc)`, `VG_(free)`, `VG_(memset)`.

## Risks And Edge Cases

- Many XXH and HUF paths depend on strict alignment contracts enforced mostly by assertions. Production builds without assertions rely on callers and static allocation layout to satisfy these constraints.
- `XXH3_64bits_withSecretandSeed()` and `XXH3_128bits_withSecretandSeed()` ignore the custom secret for inputs up to `XXH3_MIDSIZE_MAX`, using the default secret plus seed instead. This is intentional upstream behavior but is easy to misunderstand.
- `XXH3_64bits_reset_withSecret()` calls `XXH3_reset_internal()` before checking `secret == NULL` and `secretSize < XXH3_SECRET_SIZE_MIN`; however `XXH3_reset_internal()` only stores the pointer and derives size fields, with the size condition asserted. In release builds, invalid inputs are reported after state mutation.
- `XXH_alignedMalloc()` stores a one-byte offset before the returned pointer and must be paired only with `XXH_alignedFree()`.
- Huffman fast decode is deliberately narrow: little-endian, 64-bit, table log 11, enough input per stream, enough output, and no disabled-fast flag. It falls back when unsuitable, but corruption detection depends on careful pointer ordering and final stream validation.
- The HUF fast loops use manual unrolling, trailing-zero-based bit consumption, and raw table casts; small changes could break bounds assumptions or endian/layout assumptions.
- `ZSTD_DDictHashSet_emplaceDDict()` wraps the index by applying the range mask before incrementing. Because the table size is a power of two and load is bounded, this probes through the ring, but the order is unusual and should be reviewed carefully if changed.
- Several public size-discovery APIs convert internal errors into sentinel values such as `ZSTD_CONTENTSIZE_ERROR` or `0`, so callers must distinguish "unknown", "empty", and "error" according to the specific API contract.
- In-place frame decompression clamps `oBlockEnd` when input lies inside the output window to avoid overwriting unread compressed data and to constrain literal placement. This coupling depends on later `ZSTD_decompressBlock_internal()` respecting the destination capacity.
- Streaming decompression permits partial raw block consumption but sets `expected = 0` for compressed and RLE block bodies, so callers must obey `ZSTD_nextSrcSizeToDecompress*()` exactly.
- The chunk ends inside `ZSTD_loadDEntropy()`, so the final literal-length FSE table build and repeat-code parsing/validation are unresolved here.

## Unresolved Cross-Chunk References

- The first lines belong to the tail of an AVX2 XXH3 routine that starts before line 12500.
- Earlier XXH3 short 64-bit routines (`XXH3_len_0to16_64b()`, `XXH3_len_17to128_64b()`, `XXH3_len_129to240_64b()`), default secret definition, vector macro definitions, and primitive read/write/hash helpers are defined before this chunk.
- `XXH3_accumulate_512_avx512`, `XXH3_accumulate_avx512`, `XXH3_scrambleAcc_avx512`, `XXH3_initCustomSecret_avx512`, and parts of AVX2 setup are referenced through macro selection but are outside the visible start of this chunk.
- `HUF_readStats_wksp()`, bitstream primitives, FSE parsing, and many memory helper definitions are included earlier or in skipped inlined headers.
- `ZSTD_decompressBegin_usingDict()`, `ZSTD_decompressBegin_usingDDict()`, `ZSTD_decompressBlock_internal()`, `ZSTD_buildFSETable()`, `ZSTD_checkContinuity()`, and `ZSTD_getcBlockSize()` are used or prototyped here but implemented later or elsewhere.
- Legacy support hooks are conditional and unresolved in this amalgamation, including `ZSTD_isLegacy()`, `ZSTD_findFrameCompressedSizeLegacy()`, `ZSTD_decompressLegacy()`, and `ZSTD_freeLegacyStreamContext()`.
- `ZSTD_loadDEntropy()` continues past line 19120; visible code has parsed Huffman, offset-code, and match-length entropy, and has started literal-length entropy table construction but not completed it.


### chunk_363dd26f44a0_0004 lines 19121-22223

# Chunk Research: chunk_363dd26f44a0_0004

Source path: `sources/valgrind/coregrind/m_debuginfo/zstddeclib.c`
Line range: 19121-22223

## Scope

This chunk covers the end of dictionary entropy loading, decompression context and stream initialization, streaming decompression dispatch, and the full inlined `decompress/zstd_decompress_block.c` compressed-block decoder. It starts inside the already-open dictionary entropy loader, then defines dictionary insertion and DStream APIs, and ends at the wrapper for deprecated block decompression.

The central responsibilities visible here are:

- Reset and seed `ZSTD_DCtx` decompression state and dictionary references.
- Configure DStream parameters such as max window size, output buffer stability, checksum ignoring, multi-DDict reference mode, Huffman assembly disabling, and max block size.
- Run `ZSTD_decompressStream()` as a staged streaming state machine over frame headers, buffered input, direct decode, and output flushing.
- Decode compressed block headers, literal sections, sequence headers, FSE sequence tables, sequences, and final literals.
- Dispatch between regular, split-literal-buffer, and long-offset/prefetch sequence decoders, with optional BMI2-specialized wrappers.

## APIs And Data Defined

Public or externally visible decompression APIs in this range:

- `ZSTD_decompressBegin()`, `ZSTD_decompressBegin_usingDict()`, and `ZSTD_decompressBegin_usingDDict()` reset a `ZSTD_DCtx` and optionally attach raw dictionaries or prepared `ZSTD_DDict` metadata.
- `ZSTD_getDictID_fromDict()` and `ZSTD_getDictID_fromFrame()` expose dictionary ID discovery from a dictionary blob or frame header.
- `ZSTD_decompress_usingDDict()` calls `ZSTD_decompressMultiFrame()` with an optional prepared dictionary.
- DStream lifecycle helpers: `ZSTD_createDStream()`, `ZSTD_initStaticDStream()`, `ZSTD_createDStream_advanced()`, `ZSTD_freeDStream()`, `ZSTD_DStreamInSize()`, `ZSTD_DStreamOutSize()`, and `ZSTD_sizeof_DStream()`.
- DStream/session setup helpers: `ZSTD_DCtx_loadDictionary_advanced()`, `ZSTD_DCtx_loadDictionary_byReference()`, `ZSTD_DCtx_loadDictionary()`, `ZSTD_DCtx_refPrefix_advanced()`, `ZSTD_DCtx_refPrefix()`, `ZSTD_initDStream_usingDict()`, `ZSTD_initDStream()`, `ZSTD_initDStream_usingDDict()`, `ZSTD_resetDStream()`, and `ZSTD_DCtx_refDDict()`.
- Parameter helpers: `ZSTD_DCtx_setMaxWindowSize()`, `ZSTD_DCtx_setFormat()`, `ZSTD_dParam_getBounds()`, `ZSTD_DCtx_getParameter()`, `ZSTD_DCtx_setParameter()`, and `ZSTD_DCtx_reset()`.
- Sizing helpers: `ZSTD_decodingBufferSize_min()`, `ZSTD_estimateDStreamSize()`, and `ZSTD_estimateDStreamSize_fromFrame()`.
- Streaming entry points: `ZSTD_decompressStream()` and `ZSTD_decompressStream_simpleArgs()`.
- Block decoder entry points: `ZSTD_getcBlockSize()`, `ZSTD_decodeLiteralsBlock_wrapper()`, `ZSTD_buildFSETable()`, `ZSTD_decodeSeqHeaders()`, `ZSTD_decompressBlock_internal()`, `ZSTD_checkContinuity()`, `ZSTD_decompressBlock_deprecated()`, and `ZSTD_decompressBlock()`.

Important internal helpers and data:

- `ZSTD_decompress_insertDictionary()` distinguishes full zstd dictionaries from content-only dictionaries, loads entropy tables, sets `dictID`, and then references remaining dictionary content.
- `ZSTD_decompressContinueStream()` adapts `ZSTD_decompressContinue()` for buffered versus stable-output stream modes.
- `ZSTD_allocateLiteralsBuffer()` chooses literal storage location: after `dst`, in `litExtraBuffer`, or split between the output block and `litExtraBuffer`.
- `ZSTD_decodeLiteralsBlock()` decodes `set_repeat`, `set_compressed`, `set_basic`, and `set_rle` literal encodings, invoking HUF decoders for compressed literals.
- Static default decode tables `LL_defaultDTable`, `OF_defaultDTable`, and `ML_defaultDTable` provide default FSE distributions for literal lengths, offsets, and match lengths.
- `ZSTD_buildSeqTable_rle()`, `ZSTD_buildFSETable_body()`, and `ZSTD_buildSeqTable()` materialize sequence decode tables from RLE, default, repeated, or compressed table encodings.
- Sequence structs `seq_t`, `ZSTD_fseState`, and `seqState_t` hold decoded sequence values, FSE state pointers, the bitstream, and repeat offsets.
- Copy and execution helpers `ZSTD_overlapCopy8()`, `ZSTD_safecopy()`, `ZSTD_safecopyDstBeforeSrc()`, `ZSTD_execSequenceEnd()`, `ZSTD_execSequenceEndSplitLitBuffer()`, `ZSTD_execSequence()`, and `ZSTD_execSequenceSplitLitBuffer()` regenerate output from literals and matches.
- `ZSTD_decodeSequence()` reads one sequence from the bitstream, including repeat-offset rules and 32-bit long-offset handling.
- `ZSTD_decompressSequences_bodySplitLitBuffer()`, `ZSTD_decompressSequences_body()`, and `ZSTD_decompressSequencesLong_body()` implement the main sequence regeneration loops.
- Dispatch wrappers `ZSTD_decompressSequences()`, `ZSTD_decompressSequencesSplitLitBuffer()`, and `ZSTD_decompressSequencesLong()` select BMI2 variants when enabled.
- `ZSTD_getOffsetInfo()` and `ZSTD_maxShortOffset()` support long-offset and prefetch decoder selection.

## Control Flow

Dictionary and context setup begins by completing entropy-table loading from a full dictionary: the visible tail validates three repeat offsets against dictionary content size and stores them in `entropy->rep`. `ZSTD_decompress_insertDictionary()` then chooses between content-only mode and full dictionary mode by checking `ZSTD_MAGIC_DICTIONARY`, reads `dictID`, calls `ZSTD_loadDEntropy()`, marks literal and FSE entropy as present, and references the remaining dictionary content.

`ZSTD_decompressBegin()` is a broad DCtx reset: it initializes expected input size, frame stage, byte counters, prefix/dictionary pointers, HUF/FSE entropy flags, dictionary ID, block type, repcodes, table pointers, and frame-decompression mode. The `usingDict` and `usingDDict` variants call this reset and then insert or copy dictionary parameters. `ZSTD_decompressBegin_usingDDict()` also records whether a DDict is cold by comparing its end pointer with the current `dictEnd`, which later influences prefetch behavior.

The stream setup APIs require `streamStage == zdss_init` before mutating dictionaries or parameters. Loading a raw dictionary builds a local DDict and makes `dctx->ddict` point at it; referencing a DDict can optionally add it to `ddictSet` when multiple-Ddict mode is enabled. Reset can reset only session state, only parameters, or both, with parameter reset clearing dictionaries.

`ZSTD_decompressStream()` is the main streaming state machine:

1. Validate `input->pos <= input->size`, `output->pos <= output->size`, and stable-output-buffer requirements.
2. In `zdss_init`, initialize header/input/output positions, legacy version state, hostage byte state, and expected output buffer, then fall through.
3. In `zdss_loadHeader`, parse enough header bytes with `ZSTD_getFrameHeader_advanced()`, optionally select a DDict from a set, detect legacy frames if enabled, return a size hint when more header input is needed, and take a single-pass shortcut when the full frame and sufficient output space are already available.
4. After a complete header, call `ZSTD_decompressBegin_usingDDict()`, classify skippable versus normal frames, decode frame header fields, enforce `maxWindowSize`, apply `maxBlockSizeParam`, and resize input/output buffers as needed.
5. In `zdss_read`, ask `ZSTD_nextSrcSizeToDecompressWithInputSize()` for the next required chunk. If enough source is available, decode directly from caller input; otherwise transition to buffered load.
6. In `zdss_load`, accumulate bytes into `zds->inBuff` unless the frame is skippable, then decode the buffered chunk.
7. In `zdss_flush`, copy buffered decompressed output to the caller buffer and either resume reading or return a hint when output remains.
8. After the loop, update input/output positions, update expected stable buffer state, enforce forward-progress limits, handle frame completion and hostage-byte release, and return the next source-size hint.

Compressed-block control starts in `ZSTD_decompressBlock_internal()`. It rejects compressed blocks larger than `ZSTD_blockSizeMax(dctx)`, decodes literals, builds sequence tables from the remaining source, validates destination availability for nonzero sequence counts, chooses long-offset and prefetch modes, clears `ddictIsCold`, and dispatches to the appropriate sequence decoder.

Literal decoding first derives the literal encoding type from `istart[0] & 3`. Compressed or repeated literals parse variable-size literal headers, allocate a literal buffer, optionally prefetch a cold Huffman table, and invoke single-stream or four-stream HUF decompression. Basic literals may either be copied into an internal/split buffer or directly referenced from the compressed stream when wildcopy overread is safe. RLE literals fill the chosen literal buffer with one byte.

Sequence header decoding parses `nbSeq`, validates the FSE descriptor byte, builds LL, OF, and ML tables, and returns the header size consumed. FSE table construction uses RLE/default/repeat/compressed paths; compressed tables call `FSE_readNCount()` and then `ZSTD_buildFSETable()`.

Sequence execution decodes one `seq_t` at a time with `ZSTD_decodeSequence()`, then regenerates output by copying literals followed by a match. Fast paths use `ZSTD_copy16()` and `ZSTD_wildcopy()` when bounds allow. Slow paths handle literal-buffer exhaustion, near-end output copies, 32-bit pointer-overflow risk, ext-dict matches, and split literal buffers.

## State And Data Effects

This chunk mutates substantial `ZSTD_DCtx` and `ZSTD_DStream` state:

- Frame/session fields: `expected`, `stage`, `streamStage`, `processedCSize`, `decodedSize`, `isFrameDecompression`, `bType`, `fParams`, `hostageByte`, `noForwardProgress`, `legacyVersion`, and `previousLegacyVersion`.
- History and dictionary fields: `previousDstEnd`, `prefixStart`, `virtualStart`, `dictEnd`, `dictID`, `ddict`, `ddictLocal`, `dictUses`, `ddictSet`, and `ddictIsCold`.
- Entropy fields: `entropy.hufTable`, `entropy.LLTable`, `entropy.MLTable`, `entropy.OFTable`, `entropy.rep`, `litEntropy`, `fseEntropy`, `LLTptr`, `MLTptr`, `OFTptr`, and `HUFptr`.
- Stream buffers: `headerBuffer`, `lhSize`, `inBuff`, `inBuffSize`, `inPos`, `outBuff`, `outBuffSize`, `outStart`, `outEnd`, and `oversizedDuration`.
- Literal decoding fields: `litBuffer`, `litBufferEnd`, `litBufferLocation`, `litExtraBuffer`, `litPtr`, and `litSize`.
- Parameter fields: `maxWindowSize`, `format`, `outBufferMode`, `forceIgnoreChecksum`, `refMultipleDDicts`, `disableHufAsm`, and `maxBlockSizeParam`.

Memory effects include allocation and freeing of stream buffers via Valgrind wrappers `VG_(malloc)` and `VG_(free)` in `ZSTD_decompressStream()`, allocation of local DDicts in dictionary loading, and writes to caller-provided output buffers during block and stream decompression.

The sequence decoders update repeat offsets after a block by copying `seqState.prevOffset` back to `dctx->entropy.rep`. That state carries across blocks and is also populated from dictionaries, so corruption or missed updates affect later sequence interpretation.

## Dependencies

Visible and inferred dependencies include:

- Earlier definitions in this file for `ZSTD_DCtx`, `ZSTD_DStream`, `ZSTD_DDict`, frame headers, stream stages, dictionary helpers, reset parameter defaults, error macros, and block/frame decode primitives.
- `ZSTD_refDictContent()`, `ZSTD_loadDEntropy()`, `ZSTD_copyDDictParameters()`, `ZSTD_DDict_dictContent()`, `ZSTD_DDict_dictSize()`, `ZSTD_getDDict()`, `ZSTD_createDDict_advanced()`, `ZSTD_clearDict()`, `ZSTD_DCtx_resetParameters()`, `ZSTD_createDDictHashSet()`, `ZSTD_DDictHashSet_addDDict()`, and `ZSTD_DCtx_selectFrameDDict()` from surrounding dictionary/DDict code.
- Frame parsing and block progression helpers: `ZSTD_startingInputLength()`, `ZSTD_getFrameHeader()`, `ZSTD_getFrameHeader_advanced()`, `ZSTD_decodeFrameHeader()`, `ZSTD_findFrameCompressedSize_advanced()`, `ZSTD_nextSrcSizeToDecompress()`, `ZSTD_nextSrcSizeToDecompressWithInputSize()`, `ZSTD_nextInputType()`, `ZSTD_decompressContinue()`, `ZSTD_decompressMultiFrame()`, `ZSTD_isSkipFrame()`, and skippable-frame constants.
- Optional legacy support guarded by `ZSTD_LEGACY_SUPPORT`, including `ZSTD_isLegacy()`, `ZSTD_initLegacyStream()`, and `ZSTD_decompressLegacyStream()`.
- Common memory, bit, entropy, and CPU helpers: `MEM_readLE16/24/32`, `MEM_write64`, `MEM_32bits()`, `MEM_64bits()`, `BIT_*`, `FSE_readNCount()`, `HUF_*`, `ZSTD_memcpy()`, `ZSTD_memmove()`, `ZSTD_memset()`, `ZSTD_wildcopy()`, `ZSTD_copy8()`, `ZSTD_copy16()`, `PREFETCH_AREA()`, `PREFETCH_L1()`, and BMI2 dispatch macros.
- Zstd format constants such as `ZSTD_BLOCKSIZE_MAX`, `ZSTD_blockHeaderSize`, `ZSTD_WINDOWLOG_MAX`, `ZSTD_WINDOWLOG_ABSOLUTEMIN`, `WILDCOPY_OVERLENGTH`, `ZSTD_LITBUFFEREXTRASIZE`, `MaxLL`, `MaxML`, `MaxOff`, `LL_base`, `ML_base`, `OF_base`, and their bit-count tables.
- Valgrind-local allocation wrappers and naming conventions are used instead of standard `malloc/free` in the streaming buffer resize path.

## Risks And Invariants

- Boundary risk: lines 19121-19137 are the tail of `ZSTD_loadDEntropy()`. The HUF/FSE dictionary entropy parsing setup and earlier validation are before this chunk, so the visible repeat-offset validation is not self-contained.
- Most public configuration functions require `streamStage == zdss_init`. Calling them mid-stream returns `stage_wrong`; this invariant protects dictionary, parameter, and buffer state from changing during active decompression.
- Stable output mode is strict: after the initial call, `ZSTD_checkOutBuffer()` requires `dst`, `pos`, and `size` to exactly match the previously expected output buffer. Violations return `dstBuffer_wrong`.
- Stream buffer resizing must preserve static-context constraints. Dynamic contexts free and reallocate `inBuff`; static contexts must fit `neededInBuffSize + neededOutBuffSize` inside `staticSize - sizeof(ZSTD_DCtx)`.
- The hostage-byte logic deliberately decrements `input->pos` when output is not fully flushed at frame end. This is subtle but necessary to avoid reporting frame completion before the last output bytes are released.
- Literal storage selection is safety-critical. `ZSTD_allocateLiteralsBuffer()` and split-buffer transitions prevent later output writes from overwriting literals that have not yet been consumed.
- Fast sequence execution intentionally permits wildcopy overreads/overwrites within bounded slack. The slow paths must catch near-end cases, literal exhaustion, and 32-bit pointer overflow risks before fast wildcopies execute.
- Repeat-offset logic in `ZSTD_decodeSequence()` maps zero or invalid offsets into values that will be rejected later. A malformed stream may be detected at sequence execution rather than decode time.
- Ext-dict match handling depends on coherent `prefixStart`, `virtualStart`, and `dictEnd`. `ZSTD_checkContinuity()` updates these for non-contiguous deprecated block decompression, while frame decompression depends on surrounding context setup.
- `ZSTD_getOffsetInfo()` inspects the offset FSE table only after sequence headers have built it. Calling it with no sequences is guarded by `nbSeq != 0`; otherwise the offset table may be uninitialized.
- Conditional compilation can remove either short or long sequence decoder families. Dispatch code is wrapped carefully, but build-time combinations affect which paths are present and tested.
- The chunk has performance-sensitive inline assembly alignment for GCC/x86_64. These blocks are not semantic logic, but compiler/version changes can affect decompression performance and are intentionally specific.
- `ZSTD_decompressBlock_internal()` returns from inside conditional decoder dispatch blocks. If build flags force incompatible decoder availability, correctness depends on the preprocessor guards above matching the compile-time configuration.

## Unresolved Cross-Chunk References

- The start of `ZSTD_loadDEntropy()` and earlier dictionary entropy parsing are before line 19121.
- Definitions of `ZSTD_DCtx`, `ZSTD_DStream`, `ZSTD_DDict`, stream stage enums, block type enums, reset directives, dictionary use modes, and decompression parameters are outside this chunk.
- Raw block types other than compressed blocks, frame checksum handling, frame header parsing, and `ZSTD_decompressContinue()` are implemented earlier in the same oversized source.
- DDict construction, DDict hash-set lookup/selection, local dictionary cleanup, and fuzzing-only dictionary content fields are defined outside this range.
- The exact definitions of HUF, FSE, BIT, MEM, wildcopy, prefetch, BMI2, error, and Valgrind allocation macros are provided by earlier inlined headers or earlier chunks.
- `ZSTD_decompressBlock_internal()` is the compressed-block path only; callers that select raw, RLE, skippable, or frame-level behavior live outside this chunk.
- The next chunk after line 22223 is outside the inlined block decoder; any later aliases, exports, or file-level closing declarations are not visible here.

