# Research: sources/rust/tests/ui/c-variadic/pass-by-value-abi.rs

## Purpose
`sources/rust/tests/ui/c-variadic/pass-by-value-abi.rs` is a compile-fail UI test with inline expected diagnostics for C-variadic function parsing, ABI validation, and `VaList` handling. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Windows doesn't use `#[rustc_pass_indirectly_in_non_rustic_abis]` and is tested in CI, so is here"

## Important APIs/Data Structures
- Local functions and entry points: `take_va_list`, `take_va_list_sysv64`, `take_va_list_win64`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.
- ABI strings exercised in declarations or function items: `C`, `sysv64`, `win64`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
The test is organized as item-level functions (`take_va_list`, `take_va_list_sysv64`, `take_va_list_win64`) that the UI harness type-checks even when no runtime entry point is needed. Declarations and calls cover variadic signatures across free functions, extern blocks, inherent impls, and trait methods; the parser/type checker validates each ABI-specific case before codegen. Expected diagnostics include 1 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
imported crates/modules: `std::ffi::VaList`; feature gates: `rustc_attrs`, `c_variadic`; compile flags: `-O`; ABIs under test: `C`, `sysv64`, `win64`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file targets parsing of `...`, the `c_variadic` feature gate, ABI support tables, `VaList` language item handling, and target-specific calling convention validation. Directives present here: `check-fail`, `normalize-stderr: "randomization_seed: \d+" -> "randomization_seed: $$SEED"`, `normalize-stderr: "valid_range: 0\.\.=\d+" -> "valid_range: 0..=$$MAX"`, `normalize-stderr: "in_memory_order: \[[^\]]+\]" -> "in_memory_order: $$MEMORY_INDEX"`, `normalize-stderr: "offsets: \[[^\]]+\]" -> "offsets: $$OFFSETS"`, `revisions: x86_64 aarch64 win`, `compile-flags: -O`, `[x86_64] only-x86_64`, and 8 more. Revision-specific expectations are encoded for `x86_64 aarch64 win`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Target, backend, edition, or revision directives make the test sensitive to compiletest configuration and platform availability.
- C-variadic coverage is target-ABI sensitive; adding or removing ABI support must update both semantic expectations and diagnostics.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `fn_abi_of(take_va_list) = FnAbi {`.
- Compile flags: `-O`.
- Revisions: `x86_64 aarch64 win`.
