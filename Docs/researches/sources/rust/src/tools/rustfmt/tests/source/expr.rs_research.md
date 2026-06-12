# Research: sources/rust/src/tools/rustfmt/tests/source/expr.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `fn foo`, `struct Foo`, `impl Foo`, `const fn`, `fn bar`, `fn baz`, `fn qux`, `fn issue184`, `fn arrays`, `fn returns`, `fn addrof`, `const a`, `fn casts`, `fn unpack`, `fn indices`, `fn repeats`, plus 21 more. Rustfmt option markers: `normalize_comments: true`, `wrap_comments: true`. Conditional forms present: `#[cfg(feature = "zero")]`. Fixture metrics: 568 lines, 41 comment/doc lines, 1 macro-call occurrences detected.

## Control Flow
named functions include `foo`, `get`, `bar`, `baz`, `qux`, `issue184`, `arrays`, `returns`, plus 25 more; match expressions provide branch-formatting coverage; conditional or loop syntax exercises block layout; closures are embedded in expressions or calls.

## Dependencies
macro calls: `env`; conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `expr.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`, `wrap_comments: true`. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration.
