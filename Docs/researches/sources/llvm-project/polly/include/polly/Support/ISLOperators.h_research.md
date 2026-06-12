# Research: sources/llvm-project/polly/include/polly/Support/ISLOperators.h

## Purpose

`ISLOperators.h` provides lightweight C++ operator overloads for `isl::pw_aff` arithmetic. It lets Polly code write affine expression arithmetic with normal `+`, `-`, `*`, `/`, and `%` syntax while still using the `isl-noexceptions` C++ API underneath.

## Important APIs/Data Structures

- `isl::pw_aff`: the central piecewise affine expression type being combined.
- `isl::val`: scalar ISL values accepted as either the left or right operand.
- `isl::ctx`: obtained from the non-scalar operand when constructing an `isl::val` from a `long`.
- Overloaded operators:
  - `operator+`
  - `operator*`
  - `operator-`
  - `operator/`
  - `operator%`

Each operator has overloads for `pw_aff` with `pw_aff`, `isl::val` with `pw_aff`, `pw_aff` with `isl::val`, `long` with `pw_aff`, and `pw_aff` with `long`.

## Control Flow

All functions are inline wrappers. For scalar operands, the implementation constructs a constant `isl::pw_aff` over the domain of the other `pw_aff`, then calls the corresponding ISL method:

- addition uses `add`
- multiplication uses `mul`
- subtraction uses `sub`
- division uses `tdiv_q`
- remainder uses `tdiv_r`

No branching exists beyond overload selection at compile time.

## Dependencies

The only include is `isl/isl-noexceptions.h`. The file depends on ISL C++ bindings for domain extraction, context access, value construction, and affine arithmetic.

## Integration Points

This header is meant to be included by Polly code that manipulates `isl::pw_aff` expressions. Because all functions live in namespace `polly`, users either need that namespace in scope or qualified calls through argument-dependent lookup contexts.

## Risks

- Division and remainder intentionally use truncating division semantics (`tdiv_q` and `tdiv_r`), matching C/C++ rounding toward zero. Callers expecting floor division must not use these overloads.
- Constant operands are created over the other operand's domain. Mismatched domains between two `pw_aff` operands are delegated to ISL behavior.
- The overloads take `isl::pw_aff` and `isl::val` by value, so calls transfer or copy managed ISL objects according to the C++ wrapper semantics.

## Test/Build Signals

The header is guarded by `POLLY_ISLOPERATORS_H` and is self-contained apart from ISL. Since it only defines inline functions, compile coverage comes from downstream users instantiating these overloads. The comments explicitly document division/remainder semantics, which should be reflected in tests that compare against C/C++ integer behavior.
