# Research: sources/rust/src/tools/clippy/tests/ui/suspicious_operation_groupings.rs

## Purpose

This Clippy UI fixture exercises `suspicious_operation_groupings` behavior around operator grouping that is visually misleading. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `eq_op, manual_midpoint, and suspicious_operation_groupings`.
- Expected diagnostic markers target: `suspicious_operation_groupings`.
- Local data structures/types include `Vec3, S, SaOnly, and Nested`.
- Functions and methods used as scenarios include `eq, buggy_ab_cmp, a, do_not_give_bad_suggestions_for_this_unusual_expr, do_not_give_bad_suggestions_for_this_macro_expr, do_not_give_bad_suggestions_for_this_incorrect_expr, permissable, non_boolean_operators, odd_number_of_pairs, not_caught_by_eq_op_middle_change_left, not_caught_by_eq_op_middle_change_right, not_caught_by_eq_op_start, not_caught_by_eq_op_end, the_cross_product_should_not_lint, and ... 18 more`.
- Impl blocks exercise `Eq for Vec3, PartialEq for Vec3, and S`.
- Macros under test include `s1`.
- Harness attributes/directives include `//@compile-flags: -Zdeduplicate-diagnostics=yes, #![warn(clippy::suspicious_operation_groupings)], and #![allow(dead_code, unused_parens, clippy::eq_op, clippy::manual_midpoint)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `suspicious_operation_groupings`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `eq, buggy_ab_cmp, a, do_not_give_bad_suggestions_for_this_unusual_expr, do_not_give_bad_suggestions_for_this_macro_expr, and do_not_give_bad_suggestions_for_this_incorrect_expr`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 18, 32, 81, 87, 88, 94, 100, 106 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers local macros, trait or impl resolution, and Vec allocation or collection cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include macro expansion contexts.
- The file mostly relies on the Rust prelude plus fully qualified paths in examples.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `suspicious_operation_groupings` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@compile-flags: -Zdeduplicate-diagnostics=yes`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 236 source lines; 26 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `eq_op, manual_midpoint, and suspicious_operation_groupings`.
- Expected-failure signal comes from 26 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
