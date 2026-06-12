# Research: sources/rust/tests/rustdoc-html/default-trait-method.rs

## Purpose
- Rustdoc HTML regression fixture focused on `default-trait-method`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/default-trait-method.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 45 source lines.

## Important APIs/Data Structures
- `trait Item`
- `fn foo`
- `fn bar`
- `fn baz`
- `fn quux`
- `fn xyzzy`
- `struct Foo`
- `impl Item for Foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(min_specialization)]`
- test directive `//@ has default_trait_method/trait.Item.html`
- test directive `//@ has - '//*[@id="tymethod.foo"]' 'fn foo()'`
- test directive `//@ !has - '//*[@id="tymethod.foo"]' 'default fn foo()'`
- test directive `//@ has - '//*[@id="tymethod.bar"]' 'fn bar()'`
- test directive `//@ !has - '//*[@id="tymethod.bar"]' 'default fn bar()'`
- test directive `//@ has - '//*[@id="tymethod.baz"]' 'unsafe fn baz()'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `default-trait-method.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 20 compiletest/rustdoc directives
- directive `//@ has default_trait_method/trait.Item.html`
- directive `//@ has - '//*[@id="tymethod.foo"]' 'fn foo()'`
- directive `//@ !has - '//*[@id="tymethod.foo"]' 'default fn foo()'`
- directive `//@ has - '//*[@id="tymethod.bar"]' 'fn bar()'`
- directive `//@ !has - '//*[@id="tymethod.bar"]' 'default fn bar()'`
- directive `//@ has - '//*[@id="tymethod.baz"]' 'unsafe fn baz()'`
- directive `//@ !has - '//*[@id="tymethod.baz"]' 'default unsafe fn baz()'`
