# Research: sources/llvm-project/polly/lib/External/isl/isl_range.c

## Purpose
Computes guarded bounds and sign-filtered terms for quasi-polynomials over basic-set domains.

## Important APIs and Data Structures
Exports `isl_qpolynomial_terms_of_sign` and `isl_qpolynomial_bound_on_domain_range`. Key helpers propagate bounds through domains, determine monotonicity, convert constraints to polynomials, plug in bound positions, and collect guarded polynomial bounds.

## Control Flow
The range algorithm reasons about fixed-sign terms, derives lower/upper bounds from domain constraints, substitutes bounds into polynomials where monotonicity permits, and records guarded candidates through `struct isl_bound` callbacks.

## Dependencies
Includes context, value, constraint, set, polynomial-private, morph, and `isl_range.h` interfaces. Local file signals: 563 lines; includes `isl_ctx_private.h`, `isl/val.h`, `isl_constraint_private.h`, `isl/set.h`, `isl_polynomial_private.h`, `isl_morph.h`, `isl_range.h`; defines none declared directly.

## Integration Points
Used by polynomial bound analysis and range estimation paths that need conservative bounds over integer domains.

## Risks
Incorrect sign or monotonicity detection can produce unsound bounds. Integer versus rational bound handling and infinity sentinels are particularly sensitive.

## Test and Build Signals
Tests should cover positive/negative term extraction, bounded and unbounded domains, integer and non-integer bounds, and multi-dimensional polynomials.
