# Research: sources/rust/tests/ui/nll/issue-21232-partial-init-and-use.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: This test enumerates various cases of interest for partial [re]initialization of ADTs and tuples. See rust-lang/rust#21232, rust-lang/rust#54986, and rust-lang/rust#54987. All of tests in this file are expected to change from being rejected, at least under NLL (by rust-lang/rust#54986) to being It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
3 `struct` item(s): `S`, `Q`, `R`; 1 `enum` item(s): `Void`; 3 `impl` block(s); 3 `type` item(s): `B`, `T`, `Tvoid`; 28 `fn` item(s): `borrow_s`, `move_s`, `borrow_field`, `borrow_t`, `move_t`, `test_0000_local_fully_init_and_use_struct`, `test_0001_local_fully_init_and_use_tuple`, `test_0010_local_fully_reinit_and_use_struct`, `test_0011_local_fully_reinit_and_use_tuple`, `test_0100_local_partial_init_and_use_struct`, `test_0101_local_partial_init_and_use_tuple`, `test_0110_local_partial_reinit_and_use_struct`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, loops, method or function calls, moves/assignments, borrows/reborrows, unsafe blocks or functions, drop/destructor interaction, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 23 error. Representative markers: L97: `//~ ERROR E0381`; L103: `//~ ERROR E0381`; L110: `//~^ ERROR assign to part of moved value: `s` [E0382]`; L117: `//~^ ERROR assign to part of moved value: `t` [E0382]`. Additional markers continue through the file. Runtime or const-result assertions are present and should remain semantically equivalent.
