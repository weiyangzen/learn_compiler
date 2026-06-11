# Research: sources/mold/third-party/xxhash/xxhash.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/mold/third-party/xxhash/xxhash.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/mold/third-party/xxhash/xxhash.h/chunk-c0435e57f4a6-00001-of-00002_research.md` |
| 2 | 262144-268319 | `Docs/researches/chunks/sources/mold/third-party/xxhash/xxhash.h/chunk-c0435e57f4a6-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c0435e57f4a6-00001-of-00002`

## `sources/mold/third-party/xxhash/xxhash.h`

**Purpose:** Vendored single-header xxHash v0.8.3 implementation and API. It exposes fast non-cryptographic hash families: `XXH32`, `XXH64`, and `XXH3` 64/128-bit variants, with one-shot, streaming, canonical big-endian serialization, optional in-header implementation, and SIMD-accelerated internals.

**Important symbols/configuration:** Public API includes `XXH_versionNumber`, `XXH32`, `XXH64`, `XXH3_64bits`, `XXH3_128bits`, seeded/custom-secret variants, streaming state APIs, and canonical conversion structs/functions. Build macros materially change ABI/symbol behavior: `XXH_INLINE_ALL`, `XXH_PRIVATE_API`, `XXH_IMPLEMENTATION`, `XXH_STATIC_LINKING_ONLY`, `XXH_NAMESPACE`, `XXH_NO_STREAM`, `XXH_NO_LONG_LONG`, `XXH_NO_XXH3`, `XXH_NO_STDLIB`, `XXH_FORCE_MEMORY_ACCESS`, `XXH_SIZE_OPT`, `XXH_FORCE_ALIGN_CHECK`, `XXH_VECTOR`, and SIMD dispatch macros. `XXH_STATIC_LINKING_ONLY` exposes state layouts but explicitly says they are unstable and not safe for dynamic-link ABI use.

**Dependencies:** Standard headers are conditionally included: `<stddef.h>`, `<stdint.h>`/`<inttypes.h>`, `<limits.h>`, `<stdlib.h>`, `<string.h>`, and `<assert.h>` when debugging. Platform acceleration pulls compiler/ISA headers such as `<arm_sve.h>`, `<arm_neon.h>`, `<immintrin.h>`, `<emmintrin.h>`, `<lsxintrin.h>`, `<s390intrin.h>`, `<altivec.h>`, `<intrin.h>`, and `<mmintrin.h>` depending on macros. The implementation relies heavily on compiler attributes, builtins, intrinsics, alignment annotations, and endian/unaligned-load handling.

**Integration role:** This header can be used as declarations only, or as a full implementation when `XXH_IMPLEMENTATION`, `XXH_INLINE_ALL`, or `XXH_PRIVATE_API` is defined. It is suitable for embedding in mold without a separate `xxhash.c` when inline/private mode is desired. `XXH_NAMESPACE` exists to avoid exported-symbol collisions when multiple libraries vendor xxHash. The canonical conversion APIs are the portability boundary for persisted or cross-endian hash values.

**Implementation notes:** `XXH32` and `XXH64` use prime-based accumulator lanes, endian-aware unaligned reads, final avalanche stages, and optional streaming buffers. `XXH3` uses a 192-byte default secret, short-input specializations, 64-byte stripe accumulation for long inputs, custom secret generation, and vectorized accumulate/scramble paths for AVX512, AVX2, SSE2, NEON/WASM SIMD128, VSX/ZVector, SVE, LSX, and scalar fallback. Streaming `XXH3_state_s` has a strict 64-byte alignment requirement; `XXH3_createState()` uses a custom aligned allocator.

**Risks:** This is non-cryptographic; comments explicitly warn against relying on unseeded hashes for adversarial collision resistance. Many API contracts are preconditions rather than runtime checks: nonzero lengths require valid readable input, custom secrets must be at least `XXH3_SECRET_SIZE_MIN`, and state pointers must be valid. Some internal assertions disappear in release builds. The visible `XXH3_64bits_reset_withSecret()` mutates state via `XXH3_reset_internal()` before checking `secret == NULL` or `secretSize < XXH3_SECRET_SIZE_MIN`, so callers must still obey the documented preconditions even though an error code is returned afterward. Direct access to static-linking-only state fields risks ABI breakage across xxHash versions.

**Study notes:** Treat the file as both public API and performance-sensitive implementation. When auditing build behavior, first identify which macros the including translation unit defines, because they decide symbol visibility, implementation emission, streaming support, vector ISA, allocator behavior, and ABI exposure. The provided chunk ends mid-function in the XXH3 128-bit streaming reset section, so notes here cover only the visible portion.

### Chunk 2: `chunk-c0435e57f4a6-00002-of-00002`

## `sources/mold/third-party/xxhash/xxhash.h`

Partial view of the tail of xxHash’s header implementation, focused on XXH3 128-bit streaming helpers, 128-bit hash utilities, canonical byte representation, and secret generation.

Purpose:
This chunk completes parts of the XXH3/XXH128 API implementation. It exposes public functions for resetting, updating, and digesting 128-bit streaming hashes, comparing 128-bit hashes, converting hashes to/from canonical big-endian form, and generating XXH3 secrets from arbitrary seeds.

Important symbols/configuration:
- `XXH3_128bits_reset_withSeed`, `XXH3_128bits_reset_withSecretandSeed`, `XXH3_128bits_update`
  - Thin wrappers over the corresponding 64-bit XXH3 streaming state functions.
  - Reuse the same `XXH3_state_t` machinery.
- `XXH3_128bits_digest`
  - Selects `state->extSecret` or `state->customSecret`.
  - For long inputs, calls `XXH3_digest_long` then `XXH3_finalizeLong_128b`.
  - For short/midsize inputs, dispatches to `XXH3_128bits_withSeed` if `state->useSeed`, otherwise `XXH3_128bits_withSecret`.
- `XXH128_isEqual`
  - Uses `memcmp` over `XXH128_hash_t`; relies on comment assertion that the struct has no padding.
- `XXH128_cmp`
  - `qsort`-compatible comparator.
  - Compares `high64` first, then `low64`.
- `XXH128_canonicalFromHash`
  - Produces canonical byte layout by storing high 64 bits then low 64 bits in big-endian order.
  - Uses `XXH_CPU_LITTLE_ENDIAN`, `XXH_swap64`, and `XXH_memcpy`.
- `XXH128_hashFromCanonical`
  - Reads canonical representation via `XXH_readBE64`.
- `XXH3_generateSecret`
  - Validates output buffer and minimum size.
  - Repeats `customSeed` into `secretBuffer`, or uses `XXH3_kSecret` when custom seed size is zero.
  - Scrambles 16-byte segments with repeated `XXH128` hashes.
- `XXH3_generateSecret_fromSeed`
  - Builds a default-size secret using `XXH3_initCustomSecret`.
- Configuration guards:
  - Code is inside `XXH_IMPLEMENTATION`, `!XXH_NO_XXH3`, and `!XXH_NO_LONG_LONG`.
  - Streaming APIs are additionally guarded by `!XXH_NO_STREAM`.
  - GCC AVX2 optimization pragmas are popped near the end under specific compiler/optimization conditions.

Dependencies:
- Standard C: `<string.h>` for `memcmp`, `memcpy`.
- Internal xxHash helpers/macros visible by reference:
  - `XXH_PUBLIC_API`, `XXH_NOESCAPE`, `XXH_FORCE_INLINE`, `XXH_ALIGN`
  - `XXH_ASSERT`, `XXH_STATIC_ASSERT`
  - `XXH_ACC_ALIGN`, `XXH_SEC_ALIGN`
  - `XXH3_MIDSIZE_MAX`, `XXH_ACC_NB`, `XXH_STRIPE_LEN`
  - `XXH_SECRET_MERGEACCS_START`, `XXH3_SECRET_SIZE_MIN`, `XXH_SECRET_DEFAULT_SIZE`
  - endian helpers such as `XXH_readLE64`, `XXH_writeLE64`, `XXH_readBE64`, `XXH_swap64`.

Integration role:
This is vendored hash implementation code used as a header-only or implementation-in-header dependency. For mold or other binary tooling, these APIs provide fast deterministic hashing and canonical serialization of 128-bit hash values, which matters for stable cross-platform behavior.

Risks:
- `XXH128_isEqual` depends on `XXH128_hash_t` having no padding; ABI/layout changes would break equality semantics.
- `XXH128_cmp` directly casts `void*` to `XXH128_hash_t*`; callers must pass properly aligned objects.
- `XXH3_generateSecret` has different behavior under debug vs production: debug asserts, production returns `XXH_ERROR`.
- Secret generation mutates caller-provided buffers and requires `secretSize >= XXH3_SECRET_SIZE_MIN`.
- Canonical conversion assumes the internal endian helpers are correct and that canonical format remains high64-first.

Study notes:
- The 128-bit streaming API deliberately reuses 64-bit reset/update state handling; only digest finalization differs.
- Canonical representation is big-endian and portable, unlike raw struct memory.
- Secret generation is deterministic: repeated seed material is mixed with XXH128-derived 16-byte scramblers.
- The final `#pragma GCC pop_options` indicates earlier code temporarily changed GCC optimization options for AVX2 builds.
