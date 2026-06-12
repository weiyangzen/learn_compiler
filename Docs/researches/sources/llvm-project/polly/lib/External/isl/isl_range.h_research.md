# Research: sources/llvm-project/polly/lib/External/isl/isl_range.h

## Purpose
Declares the internal range-analysis entry points for quasi-polynomial bounds.

## Important APIs and Data Structures
`isl_qpolynomial_bound_on_domain_range` fills an `isl_bound` from a basic set and polynomial; `isl_qpolynomial_terms_of_sign` extracts terms matching a requested sign classification.

## Control Flow
No runtime flow is present in the header; it exposes the implementation in `isl_range.c` to internal users.

## Dependencies
Includes `isl_bound.h`, which supplies `struct isl_bound` and related callback contracts. Local file signals: 7 lines; includes `isl_bound.h`; defines none declared directly.

## Integration Points
Bridges polynomial analysis code to the range implementation without exposing the helper internals.

## Risks
The APIs use ownership-taking parameters, so callers must not reuse consumed basic sets or polynomials after calls.

## Test and Build Signals
Build signals are consumers compiling against the declarations. Runtime signals come from range-analysis tests using these functions indirectly.
