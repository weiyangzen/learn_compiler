# Research: sources/sparse/validation/flex-array-union-array.h

## Purpose
`sources/sparse/validation/flex-array-union-array.h` is a Sparse validation fixture for flexible array member layout and initialization rules. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `struct s_flex`, `union s`.
- Objects/globals touched by the test: `i`, `f`, `flex`, `buf`, `a`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
is a helper include fragment consumed by neighboring validation cases.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- No inline `check-*` footer is present; coverage is supplied when another listed validation file includes this fragment or when the harness treats the file as raw input.
