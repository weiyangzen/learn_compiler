# Research: sources/rust/src/tools/clippy/tests/ui/mixed_attributes_style.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `mixed_attributes_style` lint through focused positive and negative UI cases for mixed attributes style behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/mixed_attributes_style.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 102 lines and 7 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `mixed_attributes_style`, `duplicated_attributes`, `unreadable_literal`, `question_mark`.
- Crate attributes/directives: `feature(custom_inner_attributes); warn(clippy::mixed_attributes_style); allow(clippy::duplicated_attributes); allow(unused)`.
- Local definitions: fn `foo1`, fn `foo2`, fn `foo3`, fn `foo4`, fn `foo5`, fn `foo6`, fn `main`, fn `use_dummy`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `foo1`, fn `foo2`, fn `foo3`, fn `foo4`, fn `foo5`, fn `foo6`, fn `main`, fn `use_dummy`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `7` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: proc_macro_attr.
- depends on compiletest auxiliary crates: //@aux-build:proc_macro_attr.rs.
- requires feature gates: custom_inner_attributes.
- Compiletest directives present in the file: `//@aux-build:proc_macro_attr.rs` | `//@compile-flags: --test --cfg dummy_cfg`.

## Integration Points
- Integrated as a Clippy UI fixture for `mixed_attributes_style`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/mixed_attributes_style.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- `compile-flags` directives alter the rustc/compiletest invocation and must be preserved when reproducing results.
- `aux-build` directives require the named support crate(s) to be built before this fixture.
- The primary build signal is the Clippy UI comparison for `mixed_attributes_style` diagnostics at 7 annotated location(s).
