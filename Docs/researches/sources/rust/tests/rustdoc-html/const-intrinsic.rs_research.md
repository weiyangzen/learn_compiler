# Research: sources/rust/tests/rustdoc-html/const-intrinsic.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-intrinsic`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/const-intrinsic.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 25 source lines.

## Important APIs/Data Structures
- `const unsafe`
- `fn unreachable`
- `fn needs_drop`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(intrinsics, rustc_attrs)]`
- attribute `#[feature(staged_api)]`
- attribute `#[crate_name = "foo"]`
- attribute `#[stable(since="1.0.0", feature="rust1")]`
- test directive `//@ has 'foo/fn.transmute.html'`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'pub const unsafe fn transmute<T, U>(_: T) -> U'`
- test directive `//@ has 'foo/fn.unreachable.html'`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'pub unsafe fn unreachable() -> !'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `const-intrinsic.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 6 compiletest/rustdoc directives
- directive `//@ has 'foo/fn.transmute.html'`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'pub const unsafe fn transmute<T, U>(_: T) -> U'`
- directive `//@ has 'foo/fn.unreachable.html'`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'pub unsafe fn unreachable() -> !'`
- directive `//@ has 'foo/fn.needs_drop.html'`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'pub unsafe extern "C" fn needs_drop() -> !'`
