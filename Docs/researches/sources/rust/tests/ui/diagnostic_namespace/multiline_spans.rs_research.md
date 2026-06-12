# Research: sources/rust/tests/ui/diagnostic_namespace/multiline_spans.rs

## Purpose
Exercises parsing, validation, and namespace behavior for `#[diagnostic::...]` attributes.

## Important APIs/Data Structures
Primary Rust items: `trait MultiLine`, `trait MultiLine2`, `trait MultiLine3`, `trait MultiLine4`, `trait MultiLineFmt`, `trait MultiLineFmt2`, `trait MultiLineFmt3`, `trait MultiLineFmt4`. Important attributes: `#[diagnostic::on_unimplemented(message = "here is a big \ multiline string \ {unknown}")]`, `#[diagnostic::on_unimplemented(message = "here is a big \ multiline string {unknown}")]`, `#[diagnostic::on_unimplemented(message = "here is a big \ \ \ \ \ multiline string {unknown}")]`, `#[diagnostic::on_unimplemented(message = "here is a big \ multiline string \ {Self:+}")]`, `#[diagnostic::on_unimplemented(message = "here is a big \ multiline string {Self:X}")]`, `#[diagnostic::on_unimplemented(message = "here is a big \ multiline string {Self:#}")]`, `#[diagnostic::on_unimplemented(message = "here is a big \ \ \ \ \ multiline string {Self:?}")]`.

## Control Flow
annotated source lines intentionally trigger compiler diagnostics; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=8. Representative annotations: ERROR: there is no parameter `unknown` on trait `MultiLine` [malformed_diagnostic_format_literals]; ERROR: there is no parameter `unknown` on trait `MultiLine2` [malformed_diagnostic_format_literals]; ERROR: there is no parameter `unknown` on trait `MultiLine3` [malformed_diagnostic_format_literals]; ERROR: there is no parameter `unknown` on trait `MultiLine4` [malformed_diagnostic_format_literals].
