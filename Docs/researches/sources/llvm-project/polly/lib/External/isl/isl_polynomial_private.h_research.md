# Research: sources/llvm-project/polly/lib/External/isl/isl_polynomial_private.h

## Purpose

`isl_polynomial_private.h` defines the internal storage and private helper API for ISL polynomials, quasi-polynomials, piecewise quasi-polynomials, folds, terms, and their lists. It exposes enough internals for implementation files such as output, fold, and piecewise code to inspect, transform, and print these objects.

## Important APIs And Data Structures

- `struct isl_poly` is the common base with reference count, context, and variable index.
- `struct isl_poly_cst` extends `isl_poly` with rational numerator and denominator.
- `struct isl_poly_rec` extends `isl_poly` with coefficient count, allocation size, and polynomial coefficient array.
- `struct isl_qpolynomial` stores domain space, local division matrix, and polynomial expression.
- `struct isl_term` stores a single term's coefficient, domain space, div matrix, and exponent array.
- `struct isl_pw_qpolynomial_piece` and `struct isl_pw_qpolynomial` store set/qpolynomial pairs.
- `struct isl_qpolynomial_fold`, `struct isl_pw_qpolynomial_fold_piece`, and `struct isl_pw_qpolynomial_fold` store min/max folds over qpolynomial lists and piecewise fold pieces.
- The header instantiates list and piecewise template declarations for qpolynomial, piecewise qpolynomial, qpolynomial fold, and piecewise qpolynomial fold types.

Key declared operations include polynomial allocation/copy/COW/free/arithmetic; qpolynomial allocation/copy/COW/dup, constants, variable construction, arithmetic helpers, affine extraction, coefficient/degree operations, local access, piecewise COW/add-piece/project-out, fold COW/dup/list access, fold combination, optimization, morph/lift/equality substitution, and parameter realignment.

## Control Flow

The header's structures establish the ownership model used by `isl_polynomial.c`. Polynomials and qpolynomials are reference-counted and mutated through COW. Piecewise objects own arrays of domain sets and base expressions. Folds own lists of qpolynomials and carry an `isl_fold` type so fold operations know whether they represent min or max.

Template inclusions are part of the control flow at compile time. The header sets `EL` or `PW` and includes `isl_list_templ.h` and `isl_pw_templ.h`, generating type-specific list and piecewise declarations before resetting macros for the next type.

## Dependencies

The header includes `isl_int.h`, public map/polynomial/matrix headers, morph and local internals, reordering helpers, and `isl_list_private.h`. It depends on ISL's template infrastructure for generated container APIs.

## Integration Points

- `isl_polynomial.c` implements most declared operations and uses the structures directly.
- `isl_output.c` reads the private structures to print qpolynomials, folds, and piecewise expressions.
- Other expression modules can use the declared helpers to morph, lift, align, substitute, or compare qpolynomials without duplicating the recursive polynomial representation.

## Risks

Because this is a private header, consumers can access structure fields directly. That makes invariants important: `isl_poly.var < 0` must mean a constant; recursive records must have valid coefficient pointers up to `n`; qpolynomial div matrices must match the domain dimension plus div count; and piece arrays must own matching set/expression spaces.

Template macro state is fragile. Incorrect macro cleanup before or after including this header can contaminate generated declarations in nearby compilation units.

Several APIs accept or return owned objects under ISL annotations. Misusing `__isl_take`, `__isl_give`, and `__isl_keep` leads to leaks, double frees, or stale shared mutations.

## Test And Build Signals

The main build signal is successful compilation of all files that include the header after template expansion. Runtime signals come from qpolynomial arithmetic, fold operations, piecewise add/project/morph paths, and output formatting because those paths exercise the private layout directly.
