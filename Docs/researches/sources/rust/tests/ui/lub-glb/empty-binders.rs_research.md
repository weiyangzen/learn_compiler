# Research: sources/rust/tests/ui/lub-glb/empty-binders.rs

## Purpose
Exercises least-upper-bound/greatest-lower-bound type inference behavior for higher-ranked binders or object types. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `empty binders`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `lt`, `lt_in_fn`, `lt_in_contra`, `ok`, `main`; structs `Contra`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops, `match` expressions, `if`/`else` branches.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with type inference relation code for LUB/GLB computation.

## Risks
The main risk is losing the narrow regression shape by making the small fixture more idiomatic.

## Test/Build Signals
directives: check-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: Check that computing the lub works even for empty binders. | This errored in the past because LUB and GLB always | bailed out when encountering binders, even if they were.
