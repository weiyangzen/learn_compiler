# Research: sources/rust/tests/rustdoc-html/auxiliary/unstable-trait.rs

## Purpose
- Rustdoc HTML regression fixture focused on `unstable-trait`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/auxiliary/unstable-trait.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 26 source lines.

## Important APIs/Data Structures
- `trait Bar`
- `struct Foo`
- `fn stable_impl`
- `fn bar`
- `fn bar2`
- `impl Foo`
- `impl Bar for Foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(staged_api)]`
- attribute `#[stable(feature = "private_general", since = "1.0.0")]`
- attribute `#[unstable(feature = "private_trait", issue = "none")]`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- Acts as an auxiliary crate for a neighboring rustdoc-html test rather than the primary checked fixture.
- path category `rustdoc-html`
- path category `auxiliary`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- test signal comes from successful compilation and from generated rustdoc/run-make output consumed by neighboring harness files
