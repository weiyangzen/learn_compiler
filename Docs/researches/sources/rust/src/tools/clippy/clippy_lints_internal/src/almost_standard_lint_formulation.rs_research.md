# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/almost_standard_lint_formulation.rs

## Purpose
This file implements the internal `ALMOST_STANDARD_LINT_FORMULATION` tool lint, which enforces standard wording for Clippy lint documentation formulations.

## Important APIs/Data Structures
- `AlmostStandardFormulation` owns a list of `StandardFormulations`.
- `StandardFormulations` pairs a wrong-pattern `Regex` with a correction string.
- `doc_attr` extracts doc comment text and span from rustc attributes.

## Control Flow
`new` installs a regex that rewrites starts such as `Check for` or `Detects use` to `Checks for`. `check_item` targets immutable static items whose type is a lint reference, scans their doc attributes, and after seeing the relevant documentation heading checks the next non-empty documentation line against the configured formulations. When a wrong pattern matches and the line does not already start with the correction, it emits help suggesting the standard phrase.

## Dependencies
The lint depends on an internal helper `is_lint_ref_type`, Clippy diagnostics, `regex`, rustc doc attribute metadata, HIR item/static structures, lint pass APIs, and rustc spans/symbols.

## Integration Points
It is part of `clippy_lints_internal`, so it checks Clippy's own lint declarations rather than end-user crates. It reports in external macros because lint declarations can be macro-generated.

## Risks
Regex patterns are intentionally narrow and may miss nonstandard formulations outside the configured forms. The heading/next-line state machine depends on Clippy's documentation structure.

## Test/Build Signals
Tests should cover lint statics with correct wording, `Check for`, `Detect use`, `Detects uses`, empty doc lines after headings, non-lint statics, and span placement on doc comments. Build signals include rustc doc attribute or HIR static item changes.
