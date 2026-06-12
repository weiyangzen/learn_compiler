# Research: sources/rust/tests/ui/c-variadic/same-program-multiple-abis-arm.rs

## Purpose
`sources/rust/tests/ui/c-variadic/same-program-multiple-abis-arm.rs` is a run-pass test that must compile and execute successfully for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Check that multiple c-variadic calling conventions can be used in the same program."

## Important APIs/Data Structures
- Local functions and entry points: `main`, `variadic`, `variadic_aapcs`, `variadic_c`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.
- ABI strings exercised in declarations or function items: `C`, `aapcs`.
- Local/test macros invoked: `naked_asm`.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen.

## Dependencies
feature gates: `c_variadic`, `c_variadic_naked_functions`; ABIs under test: `C`, `aapcs`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation. Directives present here: `run-pass`, `only-arm`, `ignore-thumb (this test uses arm assembly)`, `only-eabihf (the assembly below requires float hardware support)`.

## Risks
- Target, backend, edition, or revision directives make the test sensitive to compiletest configuration and platform availability.
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest mode/directives: `run-pass`.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
- Target/backend filters: `only-arm`, `ignore-thumb (this test uses arm assembly)`, `only-eabihf (the assembly below requires float hardware support)`.
