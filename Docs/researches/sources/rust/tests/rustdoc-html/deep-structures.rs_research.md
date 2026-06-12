# Research: sources/rust/tests/rustdoc-html/deep-structures.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deep-structures`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deep-structures.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 104 source lines.

## Important APIs/Data Structures
- `struct A01`
- `struct A02`
- `struct A03`
- `struct A04`
- `struct A05`
- `struct A06`
- `struct A07`
- `struct A08`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_type="rlib"]`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deep-structures.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- test signal comes from successful compilation and from generated rustdoc/run-make output consumed by neighboring harness files
