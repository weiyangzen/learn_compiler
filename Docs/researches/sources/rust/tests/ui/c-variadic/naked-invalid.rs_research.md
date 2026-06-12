# Research: sources/rust/tests/ui/c-variadic/naked-invalid.rs

## Purpose
`sources/rust/tests/ui/c-variadic/naked-invalid.rs` is a compile-fail UI test with inline expected diagnostics for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior.

## Important APIs/Data Structures
- Local functions and entry points: `c_variadic_sysv64`, `c_variadic_c`, `c_variadic_rust`, `c_variadic_x86_interrupt`, `c_variadic_x86_nonsense`.
- Local data structures and aliases: `VaList`.
- ABI strings exercised in declarations or function items: `sysv64`, `C`, `Rust`, `x86-interrupt`, `nonsense`.
- Local/test macros invoked: `naked_asm`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
The test is organized as item-level functions (`c_variadic_sysv64`, `c_variadic_c`, `c_variadic_rust`, `c_variadic_x86_interrupt`, `c_variadic_x86_nonsense`) that the UI harness type-checks even when no runtime entry point is needed. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen. Expected diagnostics include 3 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
imported crates/modules: `minicore`, `minicore::*`; feature gates: `no_core`, `lang_items`, `rustc_attrs`, `c_variadic`, `c_variadic_naked_functions`, `abi_x86_interrupt`, `naked_functions_rustic_abi`; compile flags: `--target x86_64-unknown-linux-gnu`; ABIs under test: `sysv64`, `C`, `Rust`, `x86-interrupt`, `nonsense`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation. Directives present here: `add-minicore`, `compile-flags: --target x86_64-unknown-linux-gnu`, `needs-llvm-components: x86`, `ignore-backends: gcc`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Target, backend, edition, or revision directives make the test sensitive to compiletest configuration and platform availability.
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `...` is not supported for `extern "Rust"` naked functions`, `...` is not supported for `extern "x86-interrupt"` naked functions`, `invalid ABI: found `nonsense`.
- Compile flags: `--target x86_64-unknown-linux-gnu`.
- Needs/requirements: `needs-llvm-components: x86`.
- Target/backend filters: `ignore-backends: gcc`.
