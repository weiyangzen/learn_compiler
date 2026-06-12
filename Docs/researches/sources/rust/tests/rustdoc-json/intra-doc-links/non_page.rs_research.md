# Research: sources/rust/tests/rustdoc-json/intra-doc-links/non_page.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for non page. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: [`Struct::struct_field`]; [`Enum::Variant`]; [`Trait::AssocType`].

## Important APIs/Data Structures
- Declared Rust surface: function `method`, struct `Struct`, enum `Enum`, trait `Trait`, type alias `AssocType`, static/const `ASSOC_CONST`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set struct_field = "$.index[?(@.name=='struct_field')].id"`, `//@ set Variant = "$.index[?(@.name=='Variant')].id"`, `//@ set AssocType = "$.index[?(@.name=='AssocType')].id"`, `//@ set ASSOC_CONST = "$.index[?(@.name=='ASSOC_CONST')].id"`, `//@ set method = "$.index[?(@.name=='method')].id"`, `//@ is "$.index[?(@.name=='non_page')].links['`Struct::struct_field`']" $struct_field`, `//@ is "$.index[?(@.name=='non_page')].links['`Enum::Variant`']" $Variant`, `//@ is "$.index[?(@.name=='non_page')].links['`Trait::AssocType`']" $AssocType`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 34 lines, read directly from the listed source file.
- Visible harness directives include `//@ set struct_field = "$.index[?(@.name=='struct_field')].id"`, `//@ set Variant = "$.index[?(@.name=='Variant')].id"`, `//@ set AssocType = "$.index[?(@.name=='AssocType')].id"`, `//@ set ASSOC_CONST = "$.index[?(@.name=='ASSOC_CONST')].id"`, `//@ set method = "$.index[?(@.name=='method')].id"`, `//@ is "$.index[?(@.name=='non_page')].links['`Struct::struct_field`']" $struct_field`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
