# Research: sources/rust-clippy/clippy_lints_internal/src/almost_standard_lint_formulation.rs

## Purpose

`almost_standard_lint_formulation.rs` implements the internal `ALMOST_STANDARD_LINT_FORMULATION` lint. It enforces standardized wording in lint documentation's `### What it does` section.

## Important APIs and Data Structures

- `AlmostStandardFormulation` stores a list of `StandardFormulations`.
- `StandardFormulations` pairs a wrong-pattern `Regex` with the preferred correction.
- `doc_attr()` extracts raw doc comment fragments and spans.
- The lint checks static lint references using `is_lint_ref_type()`.

## Control Flow

`AlmostStandardFormulation::new()` builds the formulation table, currently rewriting patterns like `Check for` or `Detects use(s)` to `Checks for`. `check_item()` looks at immutable static items whose type is a lint reference, scans doc attributes, waits for the `What it does` heading, then checks the next non-empty line until `Why is this bad`. If the line starts with a wrong pattern but not the correction, it emits a help diagnostic.

## Dependencies

The lint depends on internal helper `lint_without_lint_pass::is_lint_ref_type`, Clippy diagnostics, `regex`, rustc HIR item/static forms, doc attribute parsing, spans, and `declare_tool_lint`.

## Integration Points

It runs in the internal lint crate to validate Clippy lint declarations. It reports as a tool lint under `clippy::ALMOST_STANDARD_LINT_FORMULATION` and is intended for Clippy contributors rather than downstream users.

## Risks

The regex table is small and wording-specific, so it may miss non-standard formulations or flag wording that is acceptable in context. It only checks the first non-empty line after `What it does`. It assumes lint docs are attached to immutable static lint references.

## Test and Build Signals

Tests should cover accepted `Checks for`, rejected `Check for`, rejected `Detects use`, blank lines after the heading, stopping at `Why is this bad`, non-lint statics, and raw doc span reporting. Build signals include doc attribute API and regex crate compatibility.
