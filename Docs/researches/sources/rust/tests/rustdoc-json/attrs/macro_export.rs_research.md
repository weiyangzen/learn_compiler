# Research: sources/rust/tests/rustdoc-json/attrs/macro_export.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON attribute coverage for macro export. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: module `module`, macro `exported`, macro `not_exported`, macro `exported_from_mod`, macro `not_exported_from_mod`.
- Attributes that affect rustdoc/compiler behavior: `#[macro_export]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ compile-flags: --document-private-items`, `//@ set exported_id = "$.index[?(@.name=='exported')].id"`, `//@ is "$.index[?(@.name=='exported')].attrs" '["macro_export"]'`, `//@ is "$.index[?(@.name=='exported')].visibility" '"public"'`, `//@ set not_exported_id = "$.index[?(@.name=='not_exported')].id"`, `//@ is "$.index[?(@.name=='not_exported')].attrs" []`, `//@ is "$.index[?(@.name=='not_exported')].visibility" '"crate"'`, `//@ set module_id = "$.index[?(@.name=='module')].id"`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[macro_export]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 40 lines, read directly from the listed source file.
- Visible harness directives include `//@ compile-flags: --document-private-items`, `//@ set exported_id = "$.index[?(@.name=='exported')].id"`, `//@ is "$.index[?(@.name=='exported')].attrs" '["macro_export"]'`, `//@ is "$.index[?(@.name=='exported')].visibility" '"public"'`, `//@ set not_exported_id = "$.index[?(@.name=='not_exported')].id"`, `//@ is "$.index[?(@.name=='not_exported')].attrs" []`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
