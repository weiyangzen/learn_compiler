# Research: sources/rust/src/tools/rustfmt/tests/source/impls.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `impl Foo`, `fn foo`, `const Baz`, `type FooBar`, `impl Visible`, `const C`, `type T`, `fn f`, `fn g`, `impl Boo`, `fn boo`, `mod a`, `mod b`, `impl Blah`, `fn boop`, `impl X`, plus 15 more. Rustfmt option markers: `normalize_comments: true`. Fixture metrics: 178 lines, 19 comment/doc lines, 2 macro-call occurrences detected.

## Control Flow
named functions include `foo`, `f`, `g`, `boo`, `boop`, `do_parse`, `bar`, `bad`, plus 5 more; conditional or loop syntax exercises block layout.

## Dependencies
macro calls: `add_fun`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `impls.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`.
