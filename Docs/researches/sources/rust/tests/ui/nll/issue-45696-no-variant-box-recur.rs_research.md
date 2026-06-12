# Research: sources/rust/tests/ui/nll/issue-45696-no-variant-box-recur.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: rust-lang/rust#45696: This test checks the compiler won't infinite loop when you declare a variable of type `struct A(Box<A>, ...);` (which is impossible to construct but *is* possible to declare; see also issues #4287, #44933, and #52852). This test has structs and functions that are by definition unusable

## Important APIs/Data Structures
6 `struct` item(s): `C`, `D`, `E`, `F`, `G`, `H`; 2 `enum` item(s): `I`, `J`; 9 `fn` item(s): `impossible_to_call_c`, `impossible_to_call_d`, `impossible_to_call_e`, `impossible_to_call_f`, `impossible_to_call_g`, `impossible_to_call_h`, `impossible_to_call_i`, `impossible_to_call_j`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises loops, method or function calls.

## Dependencies
Explicit dependencies include `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The executable path is expected to run successfully.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ run-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
