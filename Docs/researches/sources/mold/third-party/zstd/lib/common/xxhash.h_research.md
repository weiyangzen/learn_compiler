# Research: sources/mold/third-party/zstd/lib/common/xxhash.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/mold/third-party/zstd/lib/common/xxhash.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/mold/third-party/zstd/lib/common/xxhash.h/chunk-08bf07a001c8-00001-of-00002_research.md` |
| 2 | 262144-262488 | `Docs/researches/chunks/sources/mold/third-party/zstd/lib/common/xxhash.h/chunk-08bf07a001c8-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-08bf07a001c8-00001-of-00002`

## `sources/mold/third-party/zstd/lib/common/xxhash.h`

Purpose: vendored xxHash 0.8.2 header with declarations plus optional inline/private implementation for XXH32, XXH64, and XXH3 hashing. This Zstandard-local copy adapts symbols by defaulting `XXH_NAMESPACE` to `ZSTD_`, and disables XXH3 API unless overridden by defining `XXH_NO_XXH3` at the top.

Important configuration and symbols:
- `XXH_NAMESPACE ZSTD_` prefixes public symbols to avoid collisions.
- `XXH_INLINE_ALL`, `XXH_PRIVATE_API`, `XXH_IMPLEMENTATION`, and `XXH_STATIC_LINKING_ONLY` control whether implementation and unstable state layouts are exposed.
- Stable public APIs include `XXH32`, `XXH64`, streaming state create/reset/update/digest/free functions, and canonical big-endian conversion helpers.
- XXH3-related public and internal APIs are present behind `#ifndef XXH_NO_XXH3`, including `XXH3_64bits`, `XXH3_128bits`, custom secrets, streaming state, and secret generation.
- Version macros report `0.8.2` via `XXH_VERSION_NUMBER`.
- Tuning macros include `XXH_FORCE_MEMORY_ACCESS`, `XXH_SIZE_OPT`, `XXH_FORCE_ALIGN_CHECK`, `XXH_NO_INLINE_HINTS`, `XXH3_INLINE_SECRET`, `XXH_NO_STREAM`, `XXH_NO_STDLIB`, `XXH_DEBUGLEVEL`, and SIMD selector `XXH_VECTOR`.

Dependencies:
- Standard headers: `stddef.h`, `stdint.h`/`inttypes.h`, `limits.h`, `string.h`, optionally `stdlib.h`, `assert.h`.
- Compiler/platform intrinsics: x86 SSE2/AVX2/AVX512, ARM NEON/SVE, POWER/s390 VSX/ZVector, MSVC intrinsics.
- Uses compiler attributes and builtins where available: `always_inline`, `noinline`, `malloc`, `pure`, `const`, `noescape`, `__builtin_bswap*`, `__builtin_rotateleft*`, `__builtin_unreachable`, inline assembly guards.

Integration role:
- Provides fast non-cryptographic hashing for the vendored Zstd code under namespaced symbols.
- Supports both one-shot and streaming hashing, with canonical serialization helpers for portable stored/network hash representations.
- The implementation is ABI-sensitive: state structs are only exposed under static-linking/private/inline modes and explicitly not safe for dynamic ABI use.
- SIMD code paths are selected at compile time from preprocessor target macros; there is no runtime dispatch visible in this chunk except mention of separate x86 dispatcher support.

Risks and constraints:
- Non-cryptographic hash: comments explicitly warn about intentional collisions and seed-dependent multicollisions for some XXH3 64-bit mid-size inputs.
- API preconditions matter: input must be readable for `length` bytes unless length is zero; state pointers must be non-null; custom XXH3 secrets must be at least `XXH3_SECRET_SIZE_MIN`.
- Some production paths rely on `XXH_ASSERT`; if assertions are compiled out, invalid preconditions can become undefined behavior.
- `XXH_FORCE_MEMORY_ACCESS=1/2` uses implementation-defined or non-portable unaligned reads; direct-cast mode can break on strict-alignment targets.
- XXH3 state requires 64-byte alignment. The code provides `XXH3_createState()` with manual aligned allocation; callers must not allocate this state with plain `malloc()` when using exposed struct allocation.
- `XXH3_64bits_reset_withSecret()` calls `XXH3_reset_internal()` before checking `secret == NULL` and `secretSize`, so invalid inputs may touch derived state fields before returning `XXH_ERROR`.
- ABI/layout risk is explicit for `XXH32_state_s`, `XXH64_state_s`, and `XXH3_state_s`; members are documented as internal and not stable.

Study notes:
- XXH32/XXH64 use accumulator lanes, prime multiplication, rotate mixing, and final avalanche stages.
- Streaming variants buffer partial stripes: XXH32 uses 16-byte chunks, XXH64 uses 32-byte chunks, XXH3 uses 64-byte stripes and a 256-byte internal buffer.
- Endianness is normalized through little-endian reads and big-endian canonical output.
- XXH3 has specialized short-input paths: `0..16`, `17..128`, `129..240`, then long-input stripe accumulation.
- Long XXH3 processing uses an 8-lane 64-bit accumulator initialized by `XXH3_INIT_ACC`, periodically scrambled with secret material.
- The header is heavily optimized for compiler behavior, including autovectorization suppression, target-specific multiply strategies, prefetching, and size-vs-speed switches.

### Chunk 2: `chunk-08bf07a001c8-00002-of-00002`

## `sources/mold/third-party/zstd/lib/common/xxhash.h`

This chunk is the closing tail of the `xxhash.h` implementation/header region. It finalizes compiler-option handling, C++ linkage, feature guards, and the `XXH_IMPLEMENTATION` block.

Important visible symbols/configuration:

- `__GNUC__`, `__clang__`, `__OPTIMIZE__`, and `XXH_SIZE_OPT` gate a `#pragma GCC pop_options`.
- The pragma is only restored for GCC, not Clang, when optimization is enabled and size optimization is not requested.
- `__cplusplus` closes an `extern "C"` block.
- `XXH_NO_LONG_LONG`, `XXH_NO_XXH3`, and `XXH_IMPLEMENTATION` close conditional compilation regions.

Dependencies and integration role:

- This file depends on compiler predefined macros to manage GCC-specific optimization pragmas safely.
- It is designed to be usable from both C and C++ translation units.
- The visible structure suggests this header can include implementation code when `XXH_IMPLEMENTATION` is defined.

Risks:

- Preprocessor guard balance is critical here; incorrect macro nesting earlier in the file would surface as confusing errors at these closing `#endif`s.
- The GCC-only `pop_options` must match a prior `push_options`; otherwise builds may warn or fail depending on compiler settings.
- Behavior differs intentionally across GCC, Clang, optimization levels, and `XXH_SIZE_OPT`.

Study notes:

- When debugging build issues in this file, inspect the earlier matching `#pragma GCC push_options` and the opening `#if` blocks for `XXH_NO_LONG_LONG`, `XXH_NO_XXH3`, and `XXH_IMPLEMENTATION`.
- For ABI/C++ compatibility, the closing `extern "C"` confirms the public C symbols are intended to avoid C++ name mangling when included from C++.
