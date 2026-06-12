# Research: sources/rust/src/tools/clippy/tests/ui/struct_fields.rs

## Purpose

This Clippy UI fixture exercises `struct_field_names` behavior around struct fields that repeat their type name. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `struct_field_names`.
- Expected diagnostic markers target: `struct_field_names`.
- Local data structures/types include `Data1, Data2, StructData, DataStruct, DoublePrefix, DoublePostfix, NotSnakeCase, NotSnakeCase2, Fooo, NonCaps, PubAllowed, SomeData, and ... 30 more`.
- Functions and methods used as scenarios include `main`.
- Macros under test include `mk_struct, mk_struct2, mk_struct_with_names, mk_struct_with_field_name, and mk_struct_full_def`.
- Harness attributes/directives include `//@aux-build:proc_macros.rs, #![warn(clippy::struct_field_names)], and #![allow(unused)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `struct_field_names`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 11, 21, 26, 33, 40, 47, 55, 62 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, and Vec allocation or collection cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include macro expansion contexts.
- Notable imports/externs: `extern crate proc_macros`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `struct_field_names` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@aux-build:proc_macros.rs`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 374 source lines; 26 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `struct_field_names`.
- Expected-failure signal comes from 26 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
