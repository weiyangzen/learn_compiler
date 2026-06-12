# Research: sources/rust/tests/rustdoc-html/auxiliary/all-item-types.rs

## Purpose
- Rustdoc HTML regression fixture focused on `all-item-types`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/auxiliary/all-item-types.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 22 source lines.

## Important APIs/Data Structures
- `mod foo_mod`
- `fn foo_ffn`
- `static FOO_FSTATIC`
- `type FooFType`
- `fn foo_fn`
- `trait FooTrait`
- `struct FooStruct`
- `enum FooEnum`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(extern_types)]`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- Acts as an auxiliary crate for a neighboring rustdoc-html test rather than the primary checked fixture.
- path category `rustdoc-html`
- path category `auxiliary`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- test signal comes from successful compilation and from generated rustdoc/run-make output consumed by neighboring harness files
