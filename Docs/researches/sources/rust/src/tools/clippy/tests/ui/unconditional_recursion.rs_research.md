# Research: sources/rust/src/tools/clippy/tests/ui/unconditional_recursion.rs

## Purpose

This Clippy UI fixture exercises `unconditional_recursion` behavior around functions that recurse without a terminating path. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `default_constructed_unit_structs, needless_lifetimes, only_used_in_recursion, partialeq_ne_impl, to_string_trait_impl, and unconditional_recursion`.
- Expected diagnostic markers target: `unconditional_recursion`.
- Local data structures/types include `Foo, Foo2, Foo3, Foo4, Foo5, S, S2, S3, E, Bar, S4, S5, and ... 19 more`.
- Functions and methods used as scenarios include `ne, eq, a, to_string, default, new, bar, deref, as_str, from, and main`.
- Impl blocks exercise `PartialEq for Foo, PartialEq for Foo2, PartialEq for Foo3, PartialEq for Foo4, Foo5, PartialEq for Foo5, PartialEq for S, PartialEq for S2, PartialEq for S3, PartialEq for S4, and ... 23 more`.
- Macros under test include `impl_partial_eq`.
- Harness attributes/directives include `#![warn(clippy::unconditional_recursion)], and #![allow(`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `unconditional_recursion`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `ne, eq, a, to_string, default, and new`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 16, 21, 34, 38, 50, 51, 55, 56 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, generic parameters and lifetime cases, trait or impl resolution, string/slice cases, and pattern matching control flow so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and macro expansion contexts.
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `unconditional_recursion` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 423 source lines; 27 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `default_constructed_unit_structs, needless_lifetimes, only_used_in_recursion, partialeq_ne_impl, to_string_trait_impl, and unconditional_recursion`.
- Expected-failure signal comes from 27 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
