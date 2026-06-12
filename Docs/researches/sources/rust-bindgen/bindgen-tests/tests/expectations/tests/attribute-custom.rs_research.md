# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/attribute-custom.rs

## Purpose
This snapshot verifies custom attributes declared in source comments using `rustbindgen attribute` annotations.

## Important APIs/data structures
`my_type` receives `#[derive(Debug)]`. `my_type2` receives separate `#[derive(Debug)]` and `#[derive(Clone)]` attributes. `my_type3` demonstrates multiple attributes in one annotation and receives both derives. Each struct contains one integer field with a different raw C width.

## Control flow
There is no runtime control flow.

## Dependencies
The file depends on `std::os::raw::{c_int, c_uint, c_ulong}` and Rust derive processing.

## Integration points
It is a golden output for bindgen's parsing of documentation annotations into emitted Rust attributes.

## Risks
Comment parsing is fragile. Incorrect parsing can drop attributes, merge them incorrectly, or expose malformed Rust syntax. Trait derives also affect downstream API expectations.

## Test/build signals
Successful compilation confirms the injected derives are syntactically valid. Snapshot comparison validates that all annotated types receive exactly the expected attributes.
