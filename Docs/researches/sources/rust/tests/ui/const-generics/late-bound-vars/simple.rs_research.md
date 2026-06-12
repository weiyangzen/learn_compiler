# Research: sources/rust/tests/ui/const-generics/late-bound-vars/simple.rs

## Purpose
This Rust UI test exercises late-bound lifetime interaction in const generics. The file is scoped to `sources/rust/tests/ui/const-generics/late-bound-vars` and uses the Rust test harness conventions embedded in comments and expected-diagnostic annotations.
Expected behavior signal: known-bug/ICE regression test; the harness preserves currently tracked compiler behavior.
Harness directives visible in the source: //@ known-bug: unknown

## Important APIs/Data Structures
Primary declarations and items:
- `line 15: const fn inner<'a>() -> usize where &'a (): Sized {`
- `line 19: fn test<'a>() {`
- `line 24: fn main() {`
Compiler feature gates used: `generic_const_exprs`
Const-generic constructs worth tracking:
- array lengths: `[u8; inner::<'a>()]`; `[0; inner::<'a>()]`
- const generic arguments: `::<'a>`
- where bounds: `where nested associated constants have early-bound versions of their captured // late-bound vars inserted into their generics. This gives us substitutable // lifetimes to actually use when borrow-checking the associated const, which is // lowered as a totally separate body from its parent. Since this doesn't exist, // we should just error rather than resolving this late-bound var with no // binder to actually attach it to, or worse, as a free region that can't even be // substituted correctly, and ICEing. - @compiler-errors #![feature(generic_const_exprs)] #![allow(incomplete_features)] const fn inner<'a>() -> usize where &'a (): Sized`

## Control Flow
Execution enters `main`, then instantiates the const-generic items, array expressions, trait obligations, or regression scenario needed by the test. Most behavior is compile-time: successful runs prove the compiler accepted the const arguments and any runtime assertions stay secondary.

## Dependencies
No nonlocal Rust dependencies are imported in the source. The compiler harness and standard prelude provide the surrounding environment.

## Integration Points
This report treats the file as a standalone UI test input. It integrates with rustc's UI test harness through compile directives, inline expected diagnostics, feature gates, and any auxiliary crate directives.
The tested compiler areas include const argument parsing/lowering, abstract const construction, const-evaluatability predicates, trait selection/coherence, inference, and diagnostic rendering as applicable to the declarations above.

## Risks
- feature-gate churn can move the test between unstable, accepted, or rejected behavior.

## Test/Build Signals
- Harness expectation: known-bug/ICE regression test; the harness preserves currently tracked compiler behavior.
- Source size: 26 lines; expected diagnostic markers: 0; explicit directives: 1.
- Feature gates in use should be checked against the compiler's current gate policy before moving or rewriting the test.
- The primary signal is successful checking/building/running under the UI harness configuration.
