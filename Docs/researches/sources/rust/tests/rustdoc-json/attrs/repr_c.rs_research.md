# Research: sources/rust/tests/rustdoc-json/attrs/repr_c.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON attribute coverage for repr c. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: struct `ReprCStruct`, enum `ReprCEnum`, union `ReprCUnion`.
- Attributes that affect rustdoc/compiler behavior: `#[repr(C)]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ count "$.index[?(@.name=='ReprCStruct')].attrs" 1`, `//@ is "$.index[?(@.name=='ReprCStruct')].attrs[*].repr.kind" '"c"'`, `//@ is "$.index[?(@.name=='ReprCStruct')].attrs[*].repr.int" null`, `//@ is "$.index[?(@.name=='ReprCStruct')].attrs[*].repr.packed" null`, `//@ is "$.index[?(@.name=='ReprCStruct')].attrs[*].repr.align" null`, `//@ count "$.index[?(@.name=='ReprCEnum')].attrs" 1`, `//@ is "$.index[?(@.name=='ReprCEnum')].attrs[*].repr.kind" '"c"'`, `//@ is "$.index[?(@.name=='ReprCEnum')].attrs[*].repr.int" null`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[repr(C)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 30 lines, read directly from the listed source file.
- Visible harness directives include `//@ count "$.index[?(@.name=='ReprCStruct')].attrs" 1`, `//@ is "$.index[?(@.name=='ReprCStruct')].attrs[*].repr.kind" '"c"'`, `//@ is "$.index[?(@.name=='ReprCStruct')].attrs[*].repr.int" null`, `//@ is "$.index[?(@.name=='ReprCStruct')].attrs[*].repr.packed" null`, `//@ is "$.index[?(@.name=='ReprCStruct')].attrs[*].repr.align" null`, `//@ count "$.index[?(@.name=='ReprCEnum')].attrs" 1`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
