# Research: sources/mold/third-party/xxhash/tests/sanity_test.c

Source group: `group-007425-7322be2ec1ec`
Grouped report: `Docs/researches/groups/group-007425-7322be2ec1ec_research.md`

## `sources/mold/third-party/xxhash/tests/sanity_test.c`

Purpose: standalone sanity/regression test driver for xxHash algorithms embedded in `mold`’s vendored `xxhash`. It validates one-shot, streaming, byte-by-byte, random-chunk, seeded, custom-secret, and secret-generation behavior against golden vectors from `sanity_test_vectors.h`.

Important symbols/configuration:
- `#define XXH_STATIC_LINKING_ONLY` and `#define XXH_IMPLEMENTATION` expose internal definitions and compile the implementation directly from `../xxhash.h`.
- `XSUM_NO_MAIN 1` suppresses CLI main when pulling in `xsum_os_specific.c`; the file also directly includes `xsum_output.c` and `xsum_os_specific.c`, so this test is built as a single translation unit with helper code.
- `PRIME32`, `PRIME64`, and `SANITY_BUFFER_SIZE` define deterministic test data generation.
- `abortByError` controls fail-fast behavior; `abortSanityTest()` prints guidance for regenerating vectors.
- Buffer helpers: `fillTestBuffer()`, `createSanityBuffer()`, `releaseSanityBuffer()`.
- Result checkers: `checkResult32()`, `checkResult64()`, `checkResult128()`, `checkResultTestDataSample()`.
- Algorithm exercisers: `testXXH32()`, `testXXH64()`, `testXXH3()`, `testXXH3_withSecret()`, `testXXH128()`, `testXXH128_withSecret()`, `testSecretGenerator()`.
- Randomized streaming support: `SANITY_TEST_rand()`, `SANITY_TEST_computeRandSeed()`, `SANITY_TEST_XXH3_randomUpdate()`, plus `SANITY_TEST_XXH3_update_t`.

Dependencies:
- Internal CLI support headers/sources: `xsum_arch.h`, `xsum_os_specific.h/.c`, `xsum_output.h/.c`.
- Core hash API and internals: `../xxhash.h`.
- Golden test vectors and test-data structs/macros: `sanity_test_vectors.h`.
- Standard C runtime: `assert`, `malloc/free`, `memcmp`, `exit`.

Integration role:
- Serves as a high-confidence compatibility check for vendored xxHash behavior, especially ABI-relevant hashing outputs and streaming semantics.
- Verifies equivalence across API families:
  - direct vs stateful (`XXH32/64` and `*_reset/update/digest`)
  - seeded vs zero-seed convenience APIs
  - generated-secret + `withSecretandSeed` vs `withSeed`
  - `XXH128()` aliasing `XXH3_128bits_withSeed()`
- `main()` runs vector arrays in fixed manifest order and prints total passed tests via `XSUM_log()`.

Risks:
- Heavy direct `.c` inclusion and `XXH_IMPLEMENTATION` make build behavior sensitive to macro order and duplicate-definition mistakes if reused elsewhere.
- Many helpers are duplicated by design; comments note intended sharing with other sanity-check programs, so drift between copies is a maintenance risk.
- Failures only print and optionally abort; they do not aggregate structured diagnostics beyond line/test number.
- Random-chunk tests are deterministic but still order-sensitive through `randSeed`; comments explicitly note loops are not yet distribution-friendly.
- `assert()` guards many invariants, so behavior differs in `NDEBUG` builds.

Study notes:
- The file is mainly about semantic equivalence testing, not performance.
- Secret-path tests intentionally use unaligned secret buffers (`secretBuffer + 1`) to catch alignment-sensitive bugs.
- `XXH3` secret/seed equivalence is only checked for `len <= XXH3_MIDSIZE_MAX`; custom-secret equivalence with seed `0` is checked for `len > XXH3_MIDSIZE_MAX`, reflecting algorithm path differences by input size.
- The pseudorandom test buffer and chunking generator are fixed protocol inputs; changing them invalidates golden vectors and requires regenerating `sanity_test_vectors.h`.
