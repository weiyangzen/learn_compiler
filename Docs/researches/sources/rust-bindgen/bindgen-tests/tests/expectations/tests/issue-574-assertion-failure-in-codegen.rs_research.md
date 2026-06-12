# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-574-assertion-failure-in-codegen.rs

## Purpose
captures a codegen assertion regression involving anonymous generated type names.

## Important APIs/Data Structures
struct `a` and generated helper struct `_bindgen_ty_1`.

## Control Flow
no runtime control flow.

## Dependencies
standalone `repr(C)` data declarations.

## Integration Points
integrates bindgen naming for anonymous or synthesized C/C++ constructs.

## Risks
risk is assertion failure in naming/codegen or invalid anonymous type emission.

## Test/Build Signals
successful compilation of both generated structs is the signal.
