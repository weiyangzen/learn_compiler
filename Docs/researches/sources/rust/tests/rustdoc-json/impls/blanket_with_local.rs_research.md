# Research: sources/rust/tests/rustdoc-json/impls/blanket_with_local.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON impl coverage for blanket with local. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `load`, function `write`, struct `Wrapper`, trait `Load`, impl block for `Load for P`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ has "$.index[?(@.name=='Load')]"`, `//@ has "$.index[?(@.name=='load')]"`, `//@ has "$.index[?(@.name=='write')]"`, `//@ has "$.index[?(@.name=='Wrapper')]"`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 18 lines, read directly from the listed source file.
- Visible harness directives include `//@ has "$.index[?(@.name=='Load')]"`, `//@ has "$.index[?(@.name=='load')]"`, `//@ has "$.index[?(@.name=='write')]"`, `//@ has "$.index[?(@.name=='Wrapper')]"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
