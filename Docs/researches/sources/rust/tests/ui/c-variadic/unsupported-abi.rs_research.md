# Research: sources/rust/tests/ui/c-variadic/unsupported-abi.rs

## Purpose
`sources/rust/tests/ui/c-variadic/unsupported-abi.rs` is a compile-fail UI test with inline expected diagnostics for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Test that ABIs for which C-variadics are not supported report an error."

## Important APIs/Data Structures
- Local functions and entry points: `rust_foreign_explicit`, `c_foreign`, `c_unwind_foreign`, `cdecl_foreign`, `cdecl_unwind_foreign`, `stdcall_foreign`, `stdcall_unwind_foreign`, `thiscall_foreign`, `thiscall_unwind_foreign`, `rust_free`, `rust_free_explicit`, `c_free`, plus 27 more.
- Local data structures and aliases: `VaList`, `S`, `T`.
- ABI strings exercised in declarations or function items: `Rust`, `C`, `C-unwind`, `cdecl`, `cdecl-unwind`, `stdcall`, `stdcall-unwind`, `thiscall`, `thiscall-unwind`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
The test is organized as item-level functions (`rust_foreign_explicit`, `c_foreign`, `c_unwind_foreign`, `cdecl_foreign`, `cdecl_unwind_foreign`, `stdcall_foreign`, `stdcall_unwind_foreign`, `thiscall_foreign`) that the UI harness type-checks even when no runtime entry point is needed. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen. Expected diagnostics include 13 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
imported crates/modules: `minicore`, `minicore::*`; feature gates: `no_core`, `lang_items`, `c_variadic`; compile flags: `--target=i686-pc-windows-gnu --crate-type=rlib`; ABIs under test: `Rust`, `C`, `C-unwind`, `cdecl`, `cdecl-unwind`, `stdcall`, `stdcall-unwind`, `thiscall`, and 1 more.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation. Directives present here: `add-minicore`, `needs-llvm-components: x86`, `compile-flags: --target=i686-pc-windows-gnu --crate-type=rlib`, `ignore-backends: gcc`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Target, backend, edition, or revision directives make the test sensitive to compiletest configuration and platform availability.
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `C-variadic functions with the "Rust" calling convention are not supported`, `C-variadic functions with the "stdcall" calling convention are not supported`, `C-variadic functions with the "stdcall-unwind" calling convention are not supported`, `C-variadic functions with the "thiscall" calling convention are not supported`, `C-variadic functions with the "thiscall-unwind" calling convention are not supported`.
- Compile flags: `--target=i686-pc-windows-gnu --crate-type=rlib`.
- Needs/requirements: `needs-llvm-components: x86`.
- Target/backend filters: `ignore-backends: gcc`.
