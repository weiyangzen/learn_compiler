# Research: sources/rust/tests/ui/methods/supertrait-shadowing/auxiliary/shadowed_stability.rs

## Purpose
- This auxiliary crate defines shadowed traits and implementations consumed by the supertrait item shadowing tests.

## Important APIs/Data Structures
- Functions: `hello`.
- Traits: `A`, `B`.
- Impl blocks under test: `impl A for T`, `impl B for T`.

## Control Flow
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Unstable features enabled: `staged_api`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- Feature-gated supertrait item shadowing can change visible candidates across revisions, making scope and stability conditions part of the expected result.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
