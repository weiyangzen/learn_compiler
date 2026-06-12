# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/anon_union.rs

## Purpose
This snapshot verifies generation for anonymous unions embedded in structs, including discriminant-like state fields and nested payload structs.

## Important APIs/data structures
`TErrorResult` contains `mResult: nsresult`, `mUnionState: TErrorResult_UnionState`, and `mDetails: TErrorResult__bindgen_ty_1`. The union has `mMessage: ManuallyDrop<TErrorResult_Message>` and `mDOMExceptionInfo: ManuallyDrop<TErrorResult_DOMExceptionInfo>`. `ErrorResult` wraps `TErrorResult`.

## Control flow
Generated `Default` implementations zero-initialize union-containing structs. There is no branching or method logic.

## Dependencies
The file depends on `std::mem::ManuallyDrop`, raw C integer aliases, and layout APIs.

## Integration points
It is a golden output for anonymous union layout and generated default behavior in larger C/C++ error-result bindings.

## Risks
The Rust union does not enforce `mUnionState`; callers must keep the active payload consistent. `ManuallyDrop` avoids automatic drop semantics but increases manual safety responsibility.

## Test/build signals
Layout assertions validate the size/alignment of `ErrorResult` and related fields. Compilation also confirms the union payloads can be represented without invalid drop glue.
