# Research: sources/rust/tests/rustdoc-json/enums/variant_tuple_struct.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON enum coverage for variant tuple struct. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: enum `EnumTupleStruct`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='EnumTupleStruct')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='EnumTupleStruct')].inner.enum"`, `//@ has "$.index[?(@.name=='0')].inner.struct_field"`, `//@ set f0 = "$.index[?(@.name=='0')].id"`, `//@ has "$.index[?(@.name=='1')].inner.struct_field"`, `//@ set f1 = "$.index[?(@.name=='1')].id"`, `//@ ismany "$.index[?(@.name=='VariantA')].inner.variant.kind.tuple[*]" $f0 $f1`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 10 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='EnumTupleStruct')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='EnumTupleStruct')].inner.enum"`, `//@ has "$.index[?(@.name=='0')].inner.struct_field"`, `//@ set f0 = "$.index[?(@.name=='0')].id"`, `//@ has "$.index[?(@.name=='1')].inner.struct_field"`, `//@ set f1 = "$.index[?(@.name=='1')].id"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
