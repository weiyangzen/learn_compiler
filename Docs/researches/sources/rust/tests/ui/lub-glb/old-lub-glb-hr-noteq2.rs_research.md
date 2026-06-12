# Research: sources/rust/tests/ui/lub-glb/old-lub-glb-hr-noteq2.rs

## Purpose
Exercises least-upper-bound/greatest-lower-bound type inference behavior for higher-ranked binders or object types. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `old lub glb hr noteq2`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `type`, `foo`, `foo_cast`, `main`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `match` expressions.

## Dependencies
test directives `[noleak] compile-flags: -Zno-leak-check`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with type inference relation code for LUB/GLB computation.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised.

## Test/Build Signals
directives: revisions: leak noleak; [noleak] compile-flags: -Zno-leak-check; [noleak] check-pass. no inline diagnostic annotations in this source. revisioned test: revisions: leak noleak.

## Source-Derived Notes
- Notable comments: Test taking the LUB of two function types that are not equatable but where | one is more general than the other. Test the case where the more general type | (`x`) is the second match arm specifically..
