# Research: sources/rust/tests/ui/nll/type-alias-free-regions.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test that we don't assume that type aliases have the same type parameters as the type they alias and then panic when we see this.

## Important APIs/Data Structures
2 `trait` item(s): `FromBox`, `FromTuple`; 1 `struct` item(s): `C`; 2 `impl` block(s); 2 `type` item(s): `A`, `B`; 5 `fn` item(s): `from_box`, `from_box`, `from_tuple`, `from_tuple`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Explicit dependencies include `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L17: `//~ ERROR`; L27: `//~ ERROR`.
