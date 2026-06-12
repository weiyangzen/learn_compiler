# Research: sources/rust-bindgen/bindgen-tests/tests/headers/accessors.hpp

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/headers/accessors.hpp` is a C/C++ header fixture in the rust-bindgen test corpus. It focuses on input-header coverage for bindgen regression tests; doc-comment driven accessor generation. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: SomeAccessors, AllAccessors, AllUnsafeAccessors, ContradictAccessors, Replacing, Replaced, Wrapper.
- Data/layout signals: fields/members including mNoAccessor, mBothAccessors, mUnsafeAccessors, mImmutableAccessor, mAlsoBothAccessors, mNoAccessors, mAccessor, noOp, mReplaced.
- Data/layout signals: annotations: rustbindgen doc-comment directives, accessor annotations, replacement annotations.
- Scale: 47 line(s), with extracted counts of 7 struct/class item(s), 0 union item(s), 0 alias/typedef item(s), 0 function item(s), and 15 field/member occurrence(s).

## Control flow
- Doc-comment directives guide whether generated Rust includes safe, unsafe, immutable, or suppressed accessors.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- No external include or library dependency is visible in this file beyond the bindgen test harness and the language frontend used to parse it.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/headers`, so it integrates as parser input for one or more expectation snapshots.
- Comments such as `bindgen-flags` or `rustbindgen` annotations are consumed by the test harness or bindgen itself, not by ordinary C++ compilation alone.
- The header is a boundary between clang AST interpretation and bindgen Rust emission.

## Risks
- doc-comment directives must survive clang parsing and be interpreted consistently by bindgen.
- field order, padding, and access control affect generated layout and accessor shape.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- This header is an input fixture; the primary signal is the generated expectation Rust produced from it by the bindgen test harness.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
