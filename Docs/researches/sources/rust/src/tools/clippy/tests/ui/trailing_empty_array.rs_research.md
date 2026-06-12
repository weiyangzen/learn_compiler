# Research: sources/rust/src/tools/clippy/tests/ui/trailing_empty_array.rs

## Purpose

This Clippy UI fixture exercises `trailing_empty_array` behavior around trailing zero-length arrays in repr(C) structs. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `eq_op, repr_packed_without_abi, and trailing_empty_array`.
- Expected diagnostic markers target: `trailing_empty_array`.
- Local data structures/types include `RarelyUseful, OnlyField, GenericArrayType, OnlyAnotherAttribute, OnlyADeriveAttribute, ZeroSizedWithConst, ZeroSizedWithConstFunction, ZeroSizedWithConstFunction2, ZeroSizedArrayWrapper, TupleStruct, LotsOfFields, GoodReason, and ... 23 more`.
- Functions and methods used as scenarios include `compute_zero, compute_zero_from_arg, main, and oldest_empty_is_none`.
- Harness attributes/directives include `#![warn(clippy::trailing_empty_array)], and #![allow(clippy::repr_packed_without_abi)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `trailing_empty_array`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `compute_zero, compute_zero_from_arg, main, and oldest_empty_is_none`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 7, 13, 18, 25, 32, 39, 49, 58 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers configuration or revision-specific cases, and const contexts so the lint is checked across more than one AST/HIR shape.

## Dependencies

- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `trailing_empty_array` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 209 source lines; 11 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `eq_op, repr_packed_without_abi, and trailing_empty_array`.
- Expected-failure signal comes from 11 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
