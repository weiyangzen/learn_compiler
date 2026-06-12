# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/load_store_tests.rs

## Purpose

`load_store_tests.rs` generates Rust test code for ARM SVE load, store, gather, scatter, prefetch, tuple, vnum, first-faulting, and non-faulting intrinsics. It pairs generated load intrinsics with matching store intrinsics, emits executable `#[simd_test]` functions, and formats the result through the crate-level `format_code()` helper.

## Important APIs and Data Structures

- `generate_load_store_tests(load_intrinsics, store_intrinsics, out_path)` is the public entry point. It writes to either `out_path` or stdout, pairs stores with loads by transformed function names, emits a preamble, and appends SVE-only manual FFR tests.
- `generate_single_test(load, store)` constructs one test token stream from an `Intrinsic` and optional paired store.
- `LdIntrCharacteristics` summarizes properties inferred from the load intrinsic: loaded base type, return type, tuple length, vnum use, FFR use, prefetch status, replicate width, and gather/scatter argument types.
- `get_expected_range()` builds expected SVE vectors for contiguous, tuple, vnum, gather, `svld1rq`, and `svld1ro` cases.
- `PREAMBLE` is a `LazyLock<String>` containing generated test support: fixed-size data buffers, SVE assertion helpers, imports, and constants.
- `MANUAL_TESTS` adds a small SVE FFR test block when the generated input is for the `sve` target feature.

## Control Flow

`generate_load_store_tests()` opens the output writer, maps each load to a store candidate by replacing load-oriented substrings such as `svld`/`gather` with store-oriented substrings such as `svst`/`scatter`, and records whether every store was used. It then generates one token stream per load, asserts all stores were paired, parses the preamble and optional manual tests into token streams, and sends the combined source through `format_code()`.

`generate_single_test()` first derives `LdIntrCharacteristics`. It skips a known untestable class of 32-bit base-pointer gathers without offset/index because the test cannot force addresses into the low 32 bits. It then derives function identifiers, predicate helpers, data array names, vector-count calls, gather/scatter base/index/offset expressions, expected vector expressions, and assertion calls. With a store pair, the generated test initializes storage, stores generated data, checks that storage cells are zero or equal to their index, loads back, and compares vectors. Without a store pair, the generated test loads from static data arrays and compares directly.

## Dependencies

This file depends on `crate::input::InputType`, `crate::intrinsic::Intrinsic`, `crate::typekinds::{BaseType, TypeKind, ToRepr}`, and crate-level `format_code()`. It uses `quote`/`proc_macro2` for Rust code generation, `itertools::try_collect()` for error-aware collection, `LazyLock` for generated preamble construction, and `rustfmt` indirectly through `format_code()`.

## Integration Points

`main.rs` calls `generate_load_store_tests()` when `input.ctx.generate_load_store_tests` is enabled. The generated test source is written beside the generated intrinsic implementation using `make_tests_filepath()`. The produced tests integrate with the generated ARM core_arch modules, `stdarch_test::simd_test`, SVE target features, generated intrinsic names, and SVE helper intrinsics such as `svptrue_b*`, `svindex_*`, `svsetffr`, and `svrdffr`.

## Risks

The load/store pairing is name-transformation based, so new naming patterns can leave stores unpaired and trigger the final assertion. Many paths assume valid generator contracts with `unwrap()` calls on input types, test type-set indices, base types, and return types. The test model relies on static buffers sized for a maximum 2048-bit SVE vector and tuple size plus vnum offset; changes in SVE assumptions or tuple naming could invalidate generated expectations. Special cases for prefetches, FFR, 32-bit gather bases, and replicate loads are narrow and easy to miss when adding new intrinsic families.

## Test and Build Signals

Strong build signals are successful execution of the generator with load/store test generation enabled and clean `rustfmt` output. Runtime signals are generated `#[simd_test(enable = "...")]` tests passing on SVE-capable targets, all store intrinsics being paired, skipped 32-bit gather-base tests being reported intentionally, and manual FFR tests passing for SVE. Failures often surface as generator panics, invalid generated tokens, rustfmt errors, unpaired store assertions, or vector mismatch assertions in generated tests.
