# Research: sources/mold/third-party/zstd/tests/fuzzer.c

Source group: `group-007452-846bebb9ac48`
Grouped report: `Docs/researches/groups/group-007452-846bebb9ac48_research.md`

## `sources/mold/third-party/zstd/tests/fuzzer.c`
Purpose: monolithic zstd test driver combining unit tests, regression tests, API contract checks, memory-behavior probes, long-running stateful tests, and randomized fuzzing. It exercises both public APIs and internal/static-linking-only surfaces.

Important symbols/configuration:
- Global test controls: `g_displayLevel`, `g_refreshRate`, `FUZ_compressibility_default`, `nbTestsDefault`.
- Assertion/error macros: early `CHECK`/`CHECK_Z` abort immediately; later redefined versions include `seed` and `testNb` for fuzz diagnostics.
- Random/data helpers: `FUZ_rand()`, `FUZ_highbit32()`, `FUZ_rLogLength()`, `FUZ_randomLength()`, `findDiff()`.
- Sequence helpers: `FUZ_decodeSequences()`, `FUZ_getLitSize()`, `FUZ_transferLiterals()` validate sequence-generation/compress-from-sequences APIs.
- Test entrypoints: `basicUnitTests()`, `longUnitTests()`, `fuzzerTests()`, optional `FUZ_mallocTests()`, and `main()` CLI parsing.
- CLI knobs: `-i`, `-T`, `-s`, `-t`, `-P`, `-v`, `-q`, `--memtest`, `--no-big-tests`, `--long-tests`.

Dependencies:
- Public zstd/dict APIs: `zstd.h`, `zdict.h`, `zstd_errors.h`.
- Internal/private test targets: `zstd_internal.h`, `debug.h`, `fse.h`, `mem.h`, `threading.h`, `timefn.h`, `datagen.h`, `xxhash.h`.
- Platform-specific malloc accounting on macOS via `<malloc/malloc.h>`.
- Multithread coverage gated by `ZSTD_MULTITHREAD`.

Integration role:
- Acts as the central correctness stress harness for vendored zstd inside mold.
- Validates ABI-relevant behavior across context reset, dictionary attachment, magicless format, streaming/block APIs, parameter getters/setters, static contexts, skippable frames, multithreaded thread-pool reuse, and sequence APIs.
- Uses deterministic unit seeds (`basicUnitTests(0, ...)`) plus randomized fuzz seeds for broader coverage.

Risks:
- Heavy reliance on internal headers and deprecated/static-linking-only APIs makes it sensitive to upstream zstd refactors.
- Very large, stateful file; failures can be hard to localize despite good seed/test-number reporting.
- Many tests depend on exact size relationships or memory-sizing heuristics, so they can be brittle across implementation changes.
- Uses `assert()`, `abort()`, and `exit(1)` liberally; not a reusable library harness.
- Some paths are platform-conditional or expensive (`longUnitTests`, macOS malloc tests, MT tests).

Study notes:
- Read by layers: helpers/macros, targeted unit suites, long regression suites, then `fuzzerTests()` for randomized coverage.
- The file is especially useful for discovering edge-case expectations around dictionary lifecycle, parameter reset semantics, and frame-format compatibility.
- Note the deliberate validation of “same result under different API shapes” patterns: one-shot vs streaming, dict vs cdict, ordered vs disordered parameter setting, attached vs loaded dictionaries.
