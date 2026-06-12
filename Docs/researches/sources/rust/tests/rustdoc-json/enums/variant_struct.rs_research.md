# Research: sources/rust/tests/rustdoc-json/enums/variant_struct.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON enum coverage for variant struct. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: enum `EnumStruct`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='EnumStruct')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='EnumStruct')].inner.enum"`, `//@ has "$.index[?(@.name=='x')].inner.struct_field"`, `//@ set x = "$.index[?(@.name=='x')].id"`, `//@ has "$.index[?(@.name=='y')].inner.struct_field"`, `//@ set y = "$.index[?(@.name=='y')].id"`, `//@ ismany "$.index[?(@.name=='VariantS')].inner.variant.kind.struct.fields[*]" $x $y`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 10 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='EnumStruct')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='EnumStruct')].inner.enum"`, `//@ has "$.index[?(@.name=='x')].inner.struct_field"`, `//@ set x = "$.index[?(@.name=='x')].id"`, `//@ has "$.index[?(@.name=='y')].inner.struct_field"`, `//@ set y = "$.index[?(@.name=='y')].id"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
