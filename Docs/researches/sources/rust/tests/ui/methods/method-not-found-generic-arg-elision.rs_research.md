# Research: sources/rust/tests/ui/methods/method-not-found-generic-arg-elision.rs

## Purpose
- This negative UI test verifies method-not-found diagnostics and suggestions for an unavailable receiver method.
- Source comments emphasize: Test for issue 81576 Remove generic arguments if no method is found for all possible generic argument
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `method`, `distance`, `other`, `default`, `main`.
- Structs: `Wrapper2`, `Wrapper`, `Point`, `Other`, `Struct`.
- Traits: `bounds`.
- Impl blocks under test: `impl Wrapper2<'a, i8, C>`, `impl Wrapper2<'a, i16, C>`, `impl Wrapper2<'a, i32, C>`, `impl Wrapper<i8>`, `impl Wrapper<i16>`, `impl Wrapper<i32>`, `impl Wrapper<i64>`, `impl Wrapper<u8>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Imports include `std::marker::PhantomData`.
- Standard/core library touchpoints include `std::marker`, `Box`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- The test likely depends on exact diagnostic spans or suggestion text, so wording-only compiler changes may require stderr updates without changing language behavior.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR no method named `distance` found for struct `Point<i32>`, `ERROR no method named `other` found for struct `Point`, `ERROR no method named `extend` found for struct `Map`, `ERROR no method named `method` found for struct `Wrapper<bool>`, `ERROR no method named `other` found for struct `Wrapper`, `ERROR no method named `method` found for struct `Wrapper2<'_, bool, 3>`.
