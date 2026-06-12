# Research: sources/rust/src/tools/clippy/tests/ui/trivially_copy_pass_by_ref.rs

## Purpose

This Clippy UI fixture exercises `trivially_copy_pass_by_ref` behavior around cheap Copy parameters passed by reference. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `disallowed_names, extra_unused_lifetimes, needless_lifetimes, needless_pass_by_ref_mut, redundant_field_names, trivially_copy_pass_by_ref, and uninlined_format_args`.
- Expected diagnostic markers are present 18 time(s), mostly validated by adjacent UI stderr rather than a distinct extracted lint token.
- Local data structures/types include `Foo, Bar, Color, FooRef, Baz, MyTrait, MyTrait2, MyTrait3, and A`.
- Functions and methods used as scenarios include `good, good_return_implicit_lt_ref, good_return_explicit_lt_ref, good_return_implicit_lt_struct, good_return_explicit_lt_struct, bad, good2, bad2, bad_issue7518, as_ref, trait_method, trait_method2, a, c, and ... 12 more`.
- Impl blocks exercise `Foo, AsRef<u32> for Foo, Bar, and MyTrait3 for Foo`.
- Harness attributes/directives include `//@normalize-stderr-test: "\(\d+ byte\)" -> "(N byte)", //@normalize-stderr-test: "\(limit: \d+ byte\)" -> "(limit: N byte)", #![deny(clippy::trivially_copy_pass_by_ref)], and #![allow(`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `trivially_copy_pass_by_ref`.
- Scenario flow is distributed through `good, good_return_implicit_lt_ref, good_return_explicit_lt_ref, good_return_implicit_lt_struct, good_return_explicit_lt_struct, and bad`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 55, 56, 57, 65, 66, 67, 68, 71 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers const contexts, async contexts, generic parameters and lifetime cases, and trait or impl resolution so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include `core` APIs.
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `trivially_copy_pass_by_ref` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 180 source lines; 18 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `disallowed_names, extra_unused_lifetimes, needless_lifetimes, needless_pass_by_ref_mut, redundant_field_names, trivially_copy_pass_by_ref, and uninlined_format_args`.
- Expected-failure signal comes from 18 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Runtime execution is not the purpose; placeholder panics such as `unimplemented!` are acceptable because compile-time linting is the checked behavior.
