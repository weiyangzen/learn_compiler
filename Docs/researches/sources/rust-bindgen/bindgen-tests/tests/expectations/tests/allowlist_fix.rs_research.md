# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/allowlist_fix.rs

## Purpose
This expectation verifies that an allowlisted opaque type used by a C function is emitted with a usable Rust declaration. The focus is preserving the function signature and the forward-declared type.

## Important APIs/data structures
`Test` is emitted as an empty Rust enum, the standard bindgen representation for an opaque incomplete type. The extern API is `Servo_Test(a: *mut Test)`.

## Control flow
There is no Rust-side control flow. Calls cross the FFI boundary through the unsafe extern declaration.

## Dependencies
The file uses only Rust FFI syntax and raw pointers. It has no standard-library type dependency other than the implicit pointer machinery.

## Integration points
This snapshot integrates with allowlist tests that ensure referenced opaque items are retained when functions are allowlisted.

## Risks
The empty enum cannot be constructed and only supports pointer use. If bindgen emitted a sized struct instead, callers could accidentally instantiate an incomplete C type. If `Test` were omitted, the extern function would not compile.

## Test/build signals
Compilation confirms that `Servo_Test` can refer to `*mut Test` and that the opaque type survives allowlist filtering.
