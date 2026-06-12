# Research: sources/rust/tests/ui/c-variadic/roundtrip.rs

## Purpose
`sources/rust/tests/ui/c-variadic/roundtrip.rs` is a run-pass test that must compile and execute successfully for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "In rustc we implement `va_arg` for the callee reading from a VaList, but still rely on LLVM"

## Important APIs/Data Structures
- Local functions and entry points: `variadic`, `main`.
- Local data structures and aliases: `to`, `that`.
- Constants/statics: `A`, `B`.
- ABI strings exercised in declarations or function items: `C`.
- Local/test macros invoked: `roundtrip`, `roundtrip_ptr`.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen.

## Dependencies
imported crates/modules: `std::ffi::*`; feature gates: `c_variadic`, `const_c_variadic`, `const_destruct`, `const_raw_ptr_comparison`; ABIs under test: `C`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation. Directives present here: `run-pass`, `ignore-backends: gcc`.

## Risks
- Target, backend, edition, or revision directives make the test sensitive to compiletest configuration and platform availability.
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest mode/directives: `run-pass`.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
- Target/backend filters: `ignore-backends: gcc`.
