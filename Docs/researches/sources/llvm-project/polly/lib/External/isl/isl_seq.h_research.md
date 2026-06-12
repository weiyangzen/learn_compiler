# Research: sources/llvm-project/polly/lib/External/isl/isl_seq.h

## Purpose
This header declares common operations on sequences of `isl_int` values. It provides the shared vector-arithmetic API used by isl internals.

## Important APIs and Data Structures
The exposed data structure is a caller-owned `isl_int *` sequence with an explicit length. Declared APIs cover clearing, setting, negating, copying, adding/subtracting scaled vectors, exact and rounded division, linear combination, coefficient elimination, max/gcd/lcm/inner product reductions, normalization, equality/comparison predicates, substitution, and hash calculation.

## Control Flow
The header does not implement control flow, but its API implies direct mutation of caller-provided buffers. Functions either transform `dst`, inspect a sequence, or compute scalar results into an initialized output `isl_int`.

## Dependencies
It includes `sys/types.h`, `isl_int.h`, and `isl/ctx.h`, and it supports C++ callers with `extern "C"`.

## Integration Points
Any isl module that stores affine coefficients or integer rows can include this header to avoid duplicating vector arithmetic. The API is internal-style and assumes isl ownership and initialization conventions.

## Risks
The declarations do not encode aliasing restrictions, initialization requirements, or overflow-size constraints. Callers need to know which routines allow source and destination aliasing and which require exact divisibility.

## Test/Build Signals
Compilation of users of `isl_seq_*` is the primary build signal. Unit-style validation comes indirectly through constraint simplification, normalization, hashing, and affine substitution tests.
