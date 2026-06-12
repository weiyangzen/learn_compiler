# Research: sources/rust/tests/rustdoc-html/auxiliary/enum-primitive.rs

## Purpose
- Rustdoc HTML regression fixture focused on `enum-primitive`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/auxiliary/enum-primitive.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 207 source lines.

## Important APIs/Data Structures
- `mod num_traits`
- `trait FromPrimitive`
- `fn from_i64`
- `fn from_u64`
- `macro_rules! enum_from_primitive_impl_ty`
- `macro_rules! enum_from_primitive_impl`
- `macro_rules! enum_from_primitive`
- `impl $crate::FromPrimitive for $name`

## Control Flow
- `//! assert_eq!(FooBar::from_i32(17), Some(FooBar::Foo));`
- `//! assert_eq!(FooBar::from_i32(42), Some(FooBar::Bar));`
- `//! assert_eq!(FooBar::from_i32(43), Some(FooBar::Baz));`
- `//! assert_eq!(FooBar::from_i32(91), None);`
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[allow(non_upper_case_globals, unused)]`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- Acts as an auxiliary crate for a neighboring rustdoc-html test rather than the primary checked fixture.
- path category `rustdoc-html`
- path category `auxiliary`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- runtime/build assertions in the file determine pass/fail behavior
