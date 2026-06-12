# Research: sources/rust/library/stdarch/crates/stdarch-test/Cargo.toml

## Purpose

This manifest defines the `stdarch-test` support crate used by stdarch runtime and instruction assertion tests.

## Important APIs/Data Structures

The package is named `stdarch-test`, version `0.1.0`, edition `2024`. It re-exports testing macros from local crates and includes target-specific dependencies for disassembly.

## Control Flow

Cargo uses the unconditional dependencies for all targets, adds `cc` only on Windows, and adds `wasmprinter = "=0.235"` only when compiling for `wasm32`. The feature set is empty except for an empty default feature.

## Dependencies

Local dependencies are `assert-instr-macro` and `simd-test-macro`. External dependencies are `rustc-demangle`, `cfg-if`, target-specific `cc` for finding Windows toolchain disassemblers, and pinned `wasmprinter` for wasm text conversion.

## Integration Points

The crate is used by stdarch tests that need `#[simd_test]`, `#[assert_instr]`, and runtime disassembly assertions. The wasm dependency pin is an integration contract with text-format parsing in `src/wasm.rs`.

## Risks

The pinned wasm printer avoids surprise CI churn, but it also requires explicit maintenance when wasm text output or tooling expectations change. The Windows-only `cc` dependency is used for registry lookup of `dumpbin.exe`, so Windows disassembly assertions depend on Visual Studio toolchain discovery.

## Test/Build Signals

Build success confirms that macro crates and target-specific disassembly dependencies resolve. On wasm32, a change to `wasmprinter` should be accompanied by parser verification because instruction spelling and text layout can change.
