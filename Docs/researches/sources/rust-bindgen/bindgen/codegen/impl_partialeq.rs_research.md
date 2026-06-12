# Research: sources/rust-bindgen/bindgen/codegen/impl_partialeq.rs

## Purpose
`impl_partialeq.rs` generates manual `PartialEq::eq` implementations for compound types when bindgen needs explicit field-by-field comparison, including opaque blobs, non-untagged unions, base members, data fields, bitfields, vectors, and aliases.

## Important APIs/Data Structures
- `gen_partialeq_impl()` produces an optional token stream for the `eq()` method.
- `gen_field()` emits comparison tokens for a named field after inspecting its resolved `TypeKind`.
- Inputs include `BindgenContext`, `CompInfo`, owning `Item`, and the generated Rust type token used in the impl signature.
- Field metadata comes from `CompInfo`, `Field`, `FieldMethods`, and base-member storage checks.

## Control Flow
Opaque items compare `_bindgen_opaque_blob` byte slices. Non-untagged unions compare `bindgen_union_field` byte slices and assert that untagged-union mode is not active. Structs compare stored base members, then each data field, and then each named bitfield through generated getter methods. `gen_field()` compares most field kinds directly, compares vector tuple fields element by element, and follows resolved type references, template aliases, aliases, and block pointers to the underlying item before deciding comparison syntax. The generated expression joins all comparisons with `&&`.

## Dependencies
- Depends on IR compound, context, item opacity, and type-kind APIs.
- Uses field-method naming for bitfield getter comparisons.
- Uses `quote!`/`proc_macro2` token generation.

## Integration Points
- Called by compound codegen when bindgen emits a manual `PartialEq` implementation.
- Must align with generated storage names for opaque blobs, union backing fields, base members, data fields, vector tuple fields, and bitfield getters.
- Complements derive analysis: when automatic deriving is not enough, this module emits explicit logic.

## Risks
- If a struct has no comparable tokens, `#( #tokens )&&*` may need surrounding codegen assumptions to avoid an empty invalid body.
- Direct comparison assumes the field type implements `PartialEq`; derive analysis must prevent invalid impl emission.
- Union comparison is byte-oriented and only used outside untagged-union mode.
- Alias recursion depends on type resolution being acyclic or otherwise guarded by IR invariants.

## Test/Build Signals
- Expectation tests for `derive-partialeq` and no-PartialEq cases validate emitted comparison bodies.
- Generated binding compilation catches missing field names, getter names, and trait bounds.
- Runtime tests for generated layout/equality behavior would catch semantic issues in bitfield and vector comparisons.
