# Research: sources/llvm-project/polly/lib/External/isl/isl_union_pw_templ.c

## Purpose

`isl_union_pw_templ.c` generates a constructor that lifts a base expression into a union piecewise expression by first creating a piecewise expression over the universe domain.

## Important APIs and Data Structures

- Token macros construct `EL`, `PW_BASE`, `PW`, `UNION_BASE`, and `UNION` from `BASE`.
- The generated API is `isl_union_pw_${BASE}_from_${BASE}()` under macro-expanded naming.
- It composes `isl_pw_${BASE}_from_${BASE}()` with `isl_union_pw_${BASE}_from_pw_${BASE}()`.

## Control Flow

The generated function takes ownership of a base element, converts it to a piecewise expression with universe domain, and then converts that piecewise expression into the corresponding union piecewise expression. There is no local allocation beyond the delegated constructors.

## Dependencies

The file depends on the including context to define `BASE` and to provide the per-base and per-piecewise constructors. It uses only preprocessor token concatenation and isl ownership conventions.

## Integration Points

This template is part of the union piecewise expression family. It provides the convenience entry point from a scalar/base object to a union object, allowing callers to avoid manually creating the intermediate `pw_*`.

## Risks

Because all names are macro-generated, incorrect `BASE` definitions produce wrong symbol names or type mismatches at compile time. Runtime behavior depends entirely on the delegated constructors correctly preserving ownership and representing the intended universe domain.

## Test and Build Signals

Build signals should verify all expected base instantiations compile. Functional checks should construct a base value/expression, lift it with the generated function, and compare the result with explicit `from_pw_*` construction.
