# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/arg_keyword.rs

## Purpose
This snapshot verifies that bindgen avoids Rust keyword conflicts in generated function argument names.

## Important APIs/data structures
The public API is an unsafe extern function whose original parameter name would conflict with Rust syntax. Bindgen emits a legal renamed parameter, typically using a suffix such as `type_` or `type__`.

## Control flow
There is no Rust-side implementation. Calls cross directly through the FFI declaration.

## Dependencies
The binding uses raw C integer types from `std::os::raw`.

## Integration points
It is a golden output for identifier sanitization in extern function signatures.

## Risks
Renaming must preserve human traceability while producing valid Rust. A missed keyword escape would make the generated file fail to parse.

## Test/build signals
The primary signal is that the file parses and type-checks as Rust. Snapshot comparison catches changes to the sanitized argument spelling or signature.
