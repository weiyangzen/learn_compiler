# Research: sources/rust/tests/rustdoc-json/impls/issue-112852-dangling-trait-impl-id.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON impl coverage for issue 112852 dangling trait impl id. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: Not Here; Here.

## Important APIs/Data Structures
- Declared Rust surface: struct `HiddenPubStruct`, struct `NotHiddenPubStruct`, trait `PubTrait`, module `hidden`, module `not_hidden`, impl block for `crate::PubTrait for HiddenPubStruct`, impl block for `crate::PubTrait for NotHiddenPubStruct`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(hidden)]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ has "$.index[?(@.name=='PubTrait')]"`, `//@ !has "$.index[?(@.name == 'HiddenPubStruct')]"`, `//@ !has "$.index[?(@.docs == 'Not Here')]"`, `//@ has "$.index[?(@.name == 'NotHiddenPubStruct')]"`, `//@ has "$.index[?(@.docs == 'Here')]"`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(hidden)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 21 lines, read directly from the listed source file.
- Visible harness directives include `//@ has "$.index[?(@.name=='PubTrait')]"`, `//@ !has "$.index[?(@.name == 'HiddenPubStruct')]"`, `//@ !has "$.index[?(@.docs == 'Not Here')]"`, `//@ has "$.index[?(@.name == 'NotHiddenPubStruct')]"`, `//@ has "$.index[?(@.docs == 'Here')]"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
