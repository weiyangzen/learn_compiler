# Research: sources/rust/tests/ui/methods/method-lookup-order.rs

## Purpose
- This UI test exercises Rust method lookup, receiver adjustment, and call resolution for a focused language edge case.
- Source comments emphasize: ignore-tidy-linelength There are five cfg's below. I explored the set of all non-empty combinations of the below five cfg's, which is 2^5 - 1 = 31 combinations.

## Important APIs/Data Structures
- Functions: `bar`, `main`.
- Structs: `Foo`, `impl`.
- Traits: `Bar`, `MutBar`, `ValBar`, `self`.
- Type aliases: `S`.
- Macros: `all_variants_on_value`.
- Impl blocks under test: `impl Foo`, `impl Bar for Foo`, `impl MutBar for Foo`, `impl ValBar for &Foo`, `impl for &Foo!" } } #[cfg(valbar_for_etmut_foo)] impl ValBar for &m...`, `impl for &mut Foo!" } } fn main()`, `impl for &Foo!"), #[cfg(inherent_mut)] x => assert_eq!(x, "In struc...`, `impl for &Foo!"), } match f_r.bar("f_r.bar")`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- Pattern matching drives variant discrimination, method-path parsing, or dataflow over branch-sensitive places.
- Macro expansion is part of the control path, so diagnostic spans and backtraces are as important as the final semantic result.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.
- Revision and `cfg` handling make this one source contribute multiple expected outcomes to compiletest.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- The compile flags are `--check-cfg=cfg(inherent_mut,bar_for_foo,mutbar_for_foo)`, `--check-cfg=cfg(valbar_for_et_foo,valbar_for_etmut_foo)`, `--cfg inherent_mut`, `--cfg bar_for_foo`, `--cfg inherent_mut --cfg bar_for_foo`, `--cfg mutbar_for_foo`, `--cfg inherent_mut --cfg mutbar_for_foo`, `--cfg bar_for_foo --cfg mutbar_for_foo`, `--cfg inherent_mut --cfg bar_for_foo --cfg mutbar_for_foo`, `--cfg valbar_for_et_foo`, `--cfg inherent_mut --cfg valbar_for_et_foo`, `--cfg bar_for_foo --cfg valbar_for_et_foo`, `--cfg inherent_mut --cfg bar_for_foo --cfg valbar_for_et_foo`, `--cfg mutbar_for_foo --cfg valbar_for_et_foo`, `--cfg inherent_mut --cfg mutbar_for_foo --cfg valbar_for_et_foo`, `--cfg bar_for_foo --cfg mutbar_for_foo --cfg valbar_for_et_foo`, `--cfg inherent_mut --cfg bar_for_foo --cfg mutbar_for_foo --cfg valbar_for_et_foo`, `--cfg valbar_for_etmut_foo`, `--cfg inherent_mut --cfg valbar_for_etmut_foo`, `--cfg bar_for_foo --cfg valbar_for_etmut_foo`, `--cfg inherent_mut --cfg ba...
- Revision directives run the same source under these configurations: `b00001 b00010 b00011 b00100 b00101 b00110 b00111 b01000 b01001 b01100 b01101 b10000 b10001 b10010 b10011 b10101 b10111 b11000 b11001 b11101`.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
