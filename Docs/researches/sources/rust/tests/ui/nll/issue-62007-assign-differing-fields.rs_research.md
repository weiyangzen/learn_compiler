# Research: sources/rust/tests/ui/nll/issue-62007-assign-differing-fields.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Double-check we didn't go too far with our resolution to issue #62007: assigning over a field projection (`list.1 = n;` in this case) should kill only borrows of `list.1`; `list.0` can *not* necessarily be borrowed on the next iteration through the loop.

## Important APIs/Data Structures
1 `struct` item(s): `List`; 2 `fn` item(s): `to_refs`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Explicit dependencies include `Box` allocation/ownership, `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L16: `//~ ERROR cannot borrow `list.0.value` as mutable`; L17: `//~ ERROR cannot borrow `list.0.next` as mutable`.
