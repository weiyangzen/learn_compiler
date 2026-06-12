# Research: sources/rust/compiler/rustc_lint/src/ptr_nulls.rs

## Purpose

`ptr_nulls.rs` implements `useless_ptr_null_checks` and `invalid_null_arguments`. It warns when non-null values such as references, function pointers, or specially annotated function returns are checked for null, and denies passing null pointers to APIs whose safety contracts require non-null arguments.

## Important APIs and Data Structures

The pass is `PtrNullChecks`. Helpers are `useless_check` and `is_null_ptr`. It inspects HIR call, method call, binary equality, cast, and literal expressions. Diagnostics are `UselessPtrNullChecksDiag` and `InvalidNullArgumentsDiag`. It uses `RawPtr` type matching and `layout_of` to allow zero-sized types for selected pointer operations.

## Control Flow

`useless_check` peels blocks, casts, pointer cast methods, and checks for `RustcNeverReturnsNullPtr` annotated calls. After at least one cast it reports original function pointers or references. `check_expr` recognizes pointer `is_null` calls, direct calls to known unsafe pointer/slice APIs with null arguments, method `is_null`, and equality comparisons against zero or `ptr::null`. Null arguments are reported inline or through a binding depending on span containment.

## Dependencies

Dependencies include HIR expressions, diagnostic symbols for pointer APIs, local `peel_casts`, attributes, type checking, raw pointer types, and layout queries.

## Integration Points

The lint integrates with compiler diagnostic items for standard pointer functions and attributes. It runs late because it needs resolved callees and types.

## Risks

The API allowlist must match actual safety contracts. ZST handling is subtle. Cast peeling can miss equivalent patterns or over-report if provenance/non-null assumptions change.

## Test/Build Signals

Build catches symbol and type API changes. UI tests should cover fn pointers, references, annotated functions, method and associated `is_null`, equality comparisons, null literals, `ptr::null`, slice creation, pointer operations, and ZST exceptions.
