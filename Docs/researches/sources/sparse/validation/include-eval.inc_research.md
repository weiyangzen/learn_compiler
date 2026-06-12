# Research: sources/sparse/validation/include-eval.inc

## Purpose
`sources/sparse/validation/include-eval.inc` is a Sparse validation fixture for preprocessor include evaluation behavior. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `long_t`.
- Functions or callable symbols: `ok`, `ko`.

## Control Flow
The exercised flow includes explicit returns (2). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
is a helper include fragment consumed by neighboring validation cases.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- No inline `check-*` footer is present; coverage is supplied when another listed validation file includes this fragment or when the harness treats the file as raw input.
