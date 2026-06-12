# Research: sources/rust/tests/rustdoc-json/primitives/primitive_impls.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for primitive impls. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: Only core can do this; Do Nothing; impl Trait for i32.

## Important APIs/Data Structures
- Declared Rust surface: function `identity`, trait `PointeeSized`, trait `MetaSized`, trait `Sized`, trait `Trait`, module `prim_i32`, impl block for `i32`, impl block for `Trait for i32`.
- Attributes that affect rustdoc/compiler behavior: `#[lang = "pointee_sized"]`, `#[lang = "meta_sized"]`, `#[lang = "sized"]`, `#[rustc_doc_primitive = "i32"]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set impl_i32 = "$.index[?(@.docs=='Only core can do this')].id"`, `//@ set identity = "$.index[?(@.docs=='Do Nothing')].id"`, `//@ is "$.index[?(@.docs=='Only core can do this')].inner.impl.items[*]" $identity`, `//@ set Trait = "$.index[?(@.name=='Trait')].id"`, `//@ set impl_trait_for_i32 = "$.index[?(@.docs=='impl Trait for i32')].id"`, `//@ set i32 = "$.index[?(@.docs=='i32')].id"`, `//@ is "$.index[?(@.docs=='i32')].name" '"i32"'`, `//@ is "$.index[?(@.docs=='i32')].inner.primitive.name" '"i32"'`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[lang = "pointee_sized"]`, `#[lang = "meta_sized"]`, `#[lang = "sized"]`, `#[rustc_doc_primitive = "i32"]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 43 lines, read directly from the listed source file.
- Visible harness directives include `//@ set impl_i32 = "$.index[?(@.docs=='Only core can do this')].id"`, `//@ set identity = "$.index[?(@.docs=='Do Nothing')].id"`, `//@ is "$.index[?(@.docs=='Only core can do this')].inner.impl.items[*]" $identity`, `//@ set Trait = "$.index[?(@.name=='Trait')].id"`, `//@ set impl_trait_for_i32 = "$.index[?(@.docs=='impl Trait for i32')].id"`, `//@ set i32 = "$.index[?(@.docs=='i32')].id"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
