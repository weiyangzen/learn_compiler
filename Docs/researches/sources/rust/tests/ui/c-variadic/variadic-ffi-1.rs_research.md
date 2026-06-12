# Research: sources/rust/tests/ui/c-variadic/variadic-ffi-1.rs

## Purpose
`sources/rust/tests/ui/c-variadic/variadic-ffi-1.rs` is a compile-fail UI test with inline expected diagnostics for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior.

## Important APIs/Data Structures
- Local functions and entry points: `printf`, `baz`, `foo`, `bar`, `main`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.
- ABI strings exercised in declarations or function items: `stdcall`, `Rust`, `C`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen. Expected diagnostics include 6 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
imported crates/modules: `minicore`, `minicore::*`; feature gates: `no_core`, `lang_items`; compile flags: `--target=i686-pc-windows-msvc --crate-type=rlib`; ABIs under test: `stdcall`, `Rust`, `C`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation. Directives present here: `add-minicore`, `needs-llvm-components: x86`, `compile-flags: --target=i686-pc-windows-msvc --crate-type=rlib`, `ignore-backends: gcc`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Target, backend, edition, or revision directives make the test sensitive to compiletest configuration and platform availability.
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `: C-variadic functions with the "stdcall" calling convention are not supported`, `: C-variadic functions with the "Rust" calling convention are not supported`, `function takes at least 2 arguments but 0 arguments were supplied`, `function takes at least 2 arguments but 1 argument was supplied`, `mismatched types`.
- Compile flags: `--target=i686-pc-windows-msvc --crate-type=rlib`.
- Needs/requirements: `needs-llvm-components: x86`.
- Target/backend filters: `ignore-backends: gcc`.
