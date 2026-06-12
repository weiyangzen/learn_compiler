# Research: sources/rust/tests/rustdoc-json/traits/has_body.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON trait coverage for has body. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `no_self`, function `move_self`, function `ref_self`, function `no_self_def`, function `move_self_def`, function `ref_self_def`, function `method`, trait `Foo`, trait `Bar`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ has "$.index[?(@.name=='Foo')]"`, `//@ is "$.index[?(@.name=='no_self')].inner.function.has_body" false`, `//@ is "$.index[?(@.name=='move_self')].inner.function.has_body" false`, `//@ is "$.index[?(@.name=='ref_self')].inner.function.has_body" false`, `//@ is "$.index[?(@.name=='no_self_def')].inner.function.has_body" true`, `//@ is "$.index[?(@.name=='move_self_def')].inner.function.has_body" true`, `//@ is "$.index[?(@.name=='ref_self_def')].inner.function.has_body" true`, `//@ is "$.index[?(@.name=='method')].inner.function.has_body" false`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 21 lines, read directly from the listed source file.
- Visible harness directives include `//@ has "$.index[?(@.name=='Foo')]"`, `//@ is "$.index[?(@.name=='no_self')].inner.function.has_body" false`, `//@ is "$.index[?(@.name=='move_self')].inner.function.has_body" false`, `//@ is "$.index[?(@.name=='ref_self')].inner.function.has_body" false`, `//@ is "$.index[?(@.name=='no_self_def')].inner.function.has_body" true`, `//@ is "$.index[?(@.name=='move_self_def')].inner.function.has_body" true`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
