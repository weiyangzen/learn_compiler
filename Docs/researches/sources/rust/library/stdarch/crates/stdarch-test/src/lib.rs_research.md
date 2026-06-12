# Research: sources/rust/library/stdarch/crates/stdarch-test/src/lib.rs

## Purpose

This is the public runtime support layer for stdarch tests. It re-exports test macros, disassembles the current executable once, and provides assertion helpers used by generated `#[assert_instr]` and feature-gated SIMD tests.

## Important APIs/Data Structures

- `DISASSEMBLY: LazyLock<HashSet<Function>>` lazily stores parsed shim disassembly.
- `Function` stores a shim `name` and normalized instruction strings; equality and hashing use only the name.
- `assert(shim_addr, fnname, expected)` verifies that a shim contains an expected instruction and remains compact/inlined.
- `assert_skip_test_ok(name, missing_features)` reports skipped SIMD tests and can turn skips into failures under `STDARCH_TEST_EVERYTHING`.

## Control Flow

At compile time, `cfg_if!` selects wasm disassembly support for `wasm32` and native disassembly otherwise. `assert()` black-boxes the shim address to keep it emitted, looks up the function by name, trims trailing filler instructions, maps expected `unknown` to LLVM's `<unknown>` text, searches for an instruction prefix, checks architecture-specific call instructions as an inlining-failure signal, applies an instruction-count limit with several known exceptions, and panics with the full disassembly on failure.

## Dependencies

The crate depends on local macro crates, `cfg-if`, `rustc-demangle` through the native disassembly module, and target-specific disassembly tools or `wasmprinter` depending on platform. It also depends on environment variables `STDARCH_ASSERT_INSTR_LIMIT` and `STDARCH_TEST_EVERYTHING` for test behavior overrides.

## Integration Points

`assert()` is the runtime endpoint for the `assert-instr-macro` crate. `simd-test-macro` users depend on `assert_skip_test_ok` to report feature skips. Architecture modules feed a common `HashSet<Function>` abstraction regardless of native or wasm disassembly source.

## Risks

Instruction matching uses `starts_with`, with a commented-out stricter alphanumeric boundary check; this can accept ambiguous prefixes. Instruction-count thresholds encode architecture- and intrinsic-specific knowledge that can go stale as LLVM output changes. Inlining detection is implemented only for selected architectures, and x86 32-bit handling intentionally filters PIC self-calls.

## Test/Build Signals

Passing stdarch tests with `#[assert_instr]` indicates the shim was found, the expected instruction prefix appeared, the generated sequence stayed below the limit, and no forbidden call instruction was detected. Setting `STDARCH_ASSERT_INSTR_LIMIT` can isolate threshold failures; setting `STDARCH_TEST_EVERYTHING` forces feature skip paths to fail.
