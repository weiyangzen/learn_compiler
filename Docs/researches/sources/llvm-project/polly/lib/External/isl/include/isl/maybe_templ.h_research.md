# Research: sources/llvm-project/polly/lib/External/isl/include/isl/maybe_templ.h

## Purpose
`maybe_templ.h` is the generic template that defines an optional pointer wrapper for the type named by `ISL_TYPE`. It is included by type-specific maybe headers.

## Important APIs/Data Structures
The generated structure is `struct isl_maybe_<ISL_TYPE>`, typedefed to the same name. It has two fields: `isl_bool valid` and `ISL_TYPE *value`. The contract in the comment states that `value` is valid only when `valid` is `isl_bool_true`; otherwise `value` is `NULL`.

## Control Flow
The including header must define `ISL_TYPE` first. `maybe_templ.h` then expands `ISL_MAYBE(ISL_TYPE)` to create the struct and typedef. There is no include guard because the file is intended to be included multiple times with different `ISL_TYPE` values.

## Dependencies
It includes `isl/ctx.h` for `isl_bool` and isl annotations, and `isl/maybe.h` for the token-pasting macro.

## Integration Points
It backs `maybe_ast_expr.h`, `maybe_basic_set.h`, `maybe_id.h`, `maybe_pw_aff.h`, and any similar generated maybe wrappers. It provides a consistent optional-return ABI across object families.

## Risks
Because there is no include guard, accidental repeated inclusion with the same `ISL_TYPE` can redefine the same struct. The template assumes `ISL_TYPE` is a pointer-compatible object type name. It also leaves ownership management to producer/consumer APIs.

## Test/Build Signals
Compile tests should instantiate several maybe wrappers in one translation unit and verify no macro leakage after each type-specific header. Runtime checks are indirect through APIs that return maybe structs.
