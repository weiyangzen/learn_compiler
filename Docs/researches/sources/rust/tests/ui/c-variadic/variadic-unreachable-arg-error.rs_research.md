# Research: sources/rust/tests/ui/c-variadic/variadic-unreachable-arg-error.rs

## Purpose
`sources/rust/tests/ui/c-variadic/variadic-unreachable-arg-error.rs` is a check-pass test that must type-check without emitting diagnostics for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "FIXME: Ideally we could give an unreachable warning"

## Important APIs/Data Structures
- Local functions and entry points: `foo`, `main`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.
- ABI strings exercised in declarations or function items: `C`.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen.

## Dependencies
feature gates: `c_variadic`; ABIs under test: `C`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation. Directives present here: `check-pass`.

## Risks
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest mode/directives: `check-pass`.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
