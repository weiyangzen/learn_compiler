# Research: sources/llvm-project/polly/lib/External/isl/isl_bernstein.h

## Purpose

`isl_bernstein.h` declares the Bernstein bounding backend used by isl polynomial bound code. It is a small internal header that exposes the Bernstein implementation to the generic bounding dispatcher.

## Important APIs/Data Structures

- Includes `isl_bound.h`, which defines `struct isl_bound` and the bound accumulation helpers.
- Declares `isl_qpolynomial_bound_on_domain_bernstein()`, taking an owned `isl_basic_set`, an owned `isl_qpolynomial`, and a mutable `struct isl_bound *`.

## Control Flow

The header has no executable control flow. Its declaration establishes the ownership contract used by callers: the basic set and polynomial are consumed, and the computed result is added to the supplied `isl_bound`.

## Dependencies

The only direct dependency is `isl_bound.h`. The declaration also implicitly depends on isl annotation macros and types made available through the included bound/polynomial headers.

## Integration Points

`isl_bound.c` includes this header and calls the declared function when Bernstein bounding is selected. The implementation lives in `isl_bernstein.c` and writes into the `isl_bound` outputs that are later combined into piecewise fold bounds.

## Risks

Because this is an internal header without include guards, repeated inclusion currently relies on the simple declaration being idempotent. Any signature change must stay synchronized with `isl_bernstein.c` and all dispatch code in `isl_bound.c`.

## Test/Build Signals

The primary build signal is that `isl_bound.c` and `isl_bernstein.c` agree on the prototype. Runtime coverage should exercise the Bernstein option in polynomial bound tests so the declared backend is linked and called.
