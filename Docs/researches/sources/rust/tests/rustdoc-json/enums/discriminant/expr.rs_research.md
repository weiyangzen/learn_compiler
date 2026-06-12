# Research: sources/rust/tests/rustdoc-json/enums/discriminant/expr.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON enum coverage for expr. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: enum `Foo`, static/const `THREE`, static/const `EIGHT`, static/const `fn`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='Addition')].inner.variant.discriminant.value" '"0"'`, `//@ is "$.index[?(@.name=='Addition')].inner.variant.discriminant.expr" '"{ _ }"'`, `//@ is "$.index[?(@.name=='Bin')].inner.variant.discriminant.value" '"1"'`, `//@ is "$.index[?(@.name=='Bin')].inner.variant.discriminant.expr" '"0b1"'`, `//@ is "$.index[?(@.name=='Oct')].inner.variant.discriminant.value" '"2"'`, `//@ is "$.index[?(@.name=='Oct')].inner.variant.discriminant.expr" '"0o2"'`, `//@ is "$.index[?(@.name=='PubConst')].inner.variant.discriminant.value" '"3"'`, `//@ is "$.index[?(@.name=='PubConst')].inner.variant.discriminant.expr" '"THREE"'`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 39 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='Addition')].inner.variant.discriminant.value" '"0"'`, `//@ is "$.index[?(@.name=='Addition')].inner.variant.discriminant.expr" '"{ _ }"'`, `//@ is "$.index[?(@.name=='Bin')].inner.variant.discriminant.value" '"1"'`, `//@ is "$.index[?(@.name=='Bin')].inner.variant.discriminant.expr" '"0b1"'`, `//@ is "$.index[?(@.name=='Oct')].inner.variant.discriminant.value" '"2"'`, `//@ is "$.index[?(@.name=='Oct')].inner.variant.discriminant.expr" '"0o2"'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
