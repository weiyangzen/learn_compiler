# Research: sources/mold/third-party/xxhash/tests/sanity_test_vectors_generator.c

Source group: `group-007426-fc6d15f0bac5`
Grouped report: `Docs/researches/groups/group-007426-fc6d15f0bac5_research.md`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors_generator.c`
Purpose: standalone generator for `sanity_test_vectors.h`, producing deterministic expected outputs for xxHash sanity tests across `XXH32`, `XXH64`, `XXH3` 64-bit/128-bit, secret-based variants, and `XXH3_generateSecret`.

Important symbols/configuration:
- `XXH_STATIC_LINKING_ONLY` and `XXH_IMPLEMENTATION` expose internal/static-linking APIs from `xxhash.h`.
- `PRIME32`, `PRIME64`, and `fillTestBuffer()` define the fixed pseudorandom byte stream; comments explicitly say this must not change.
- `SANITY_BUFFER_SIZE` is `4096 + 64 + 1`, large enough for tested input lengths and secret-offset cases.
- Structs `XSUM_testdata32_t`, `XSUM_testdata64_t`, `XSUM_testdata128_t`, and `XSUM_testdata_sample_t` define the serialized ABI of the generated header.

Dependencies:
- Includes `../cli/xsum_arch.h` and `../cli/xsum_os_specific.h` for `XSUM_*` typedefs.
- Uses public and semi-internal xxHash APIs from `../xxhash.h`, notably `XXH3_SECRET_SIZE_MIN`, `XXH3_SECRET_DEFAULT_SIZE`, and `XXH3_generateSecret`.

Integration role:
- Bridges implementation to regression tests by materializing known-good vectors instead of recomputing them inside each test.
- Secret-based generators intentionally derive secrets from the deterministic sanity buffer (`sanityBuffer + 7`) so test data stays reproducible.

Risks:
- Repeated TODOs show duplicated logic with other sanity-check sources; drift between generator and consumers is an obvious maintenance hazard.
- `fprintf()` uses `%d` for `XSUM_U32`-typed lengths and `%llX` for 64-bit values; portable enough for current assumptions, but tied to exact typedef widths.
- `fopen()` and `malloc()` are asserted rather than gracefully handled; acceptable for test tooling, not robust for production.
- `sampleIndex` is hard-coded and only safe because chosen `secretLen` values exceed the largest sampled offset.

Study notes:
- The generator pattern is simple: compute hash via `tvgen_*`, serialize via `fprintf_*`, annotate each emitted row with array index comments.
- `generate_sanity_test_vectors()` emits type definitions into the header before array contents, so the header is self-contained aside from required xxHash types.
