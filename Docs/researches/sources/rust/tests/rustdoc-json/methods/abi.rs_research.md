# Research: sources/rust/tests/rustdoc-json/methods/abi.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for abi. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `abi_rust`, function `abi_c`, function `abi_system`, function `abi_c_unwind`, function `abi_system_unwind`, function `abi_rust_cold`, function `trait_abi_rust`, function `trait_abi_c`, function `trait_abi_system`, function `trait_abi_c_unwind`, function `trait_abi_system_unwind`, function `trait_abi_rust_cold`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ has "$.index[?(@.name=='Foo')]"`, `//@ is "$.index[?(@.name=='abi_rust')].inner.function.header.abi" \"Rust\"`, `//@ is "$.index[?(@.name=='abi_c')].inner.function.header.abi" '{"C": {"unwind": false}}'`, `//@ is "$.index[?(@.name=='abi_system')].inner.function.header.abi" '{"System": {"unwind": false}}'`, `//@ is "$.index[?(@.name=='abi_c_unwind')].inner.function.header.abi" '{"C": {"unwind": true}}'`, `//@ is "$.index[?(@.name=='abi_system_unwind')].inner.function.header.abi" '{"System": {"unwind": true}}'`, `//@ is "$.index[?(@.name=='abi_rust_cold')].inner.function.header.abi.Other" '"\"rust-cold\""'`, `//@ is "$.index[?(@.name=='trait_abi_rust')].inner.function.header.abi" \"Rust\"`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 43 lines, read directly from the listed source file.
- Visible harness directives include `//@ has "$.index[?(@.name=='Foo')]"`, `//@ is "$.index[?(@.name=='abi_rust')].inner.function.header.abi" \"Rust\"`, `//@ is "$.index[?(@.name=='abi_c')].inner.function.header.abi" '{"C": {"unwind": false}}'`, `//@ is "$.index[?(@.name=='abi_system')].inner.function.header.abi" '{"System": {"unwind": false}}'`, `//@ is "$.index[?(@.name=='abi_c_unwind')].inner.function.header.abi" '{"C": {"unwind": true}}'`, `//@ is "$.index[?(@.name=='abi_system_unwind')].inner.function.header.abi" '{"System": {"unwind": true}}'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
