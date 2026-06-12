# Research: sources/rust/tests/ui/nll/issue-62007-assign-const-index.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Issue #62007: assigning over a const-index projection of an array (in this case, `list[I] = n;`) should in theory be able to kill all borrows of `list[0]`, so that `list[0]` could be borrowed on the next iteration through the loop. Currently the compiler does not allow this. We may want to consider

## Important APIs/Data Structures
1 `struct` item(s): `List`; 2 `fn` item(s): `to_refs`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, const/static evaluation.

## Dependencies
Explicit dependencies include `Box` allocation/ownership, `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L23: `//~ ERROR cannot borrow `list[_].value` as mutable`; L24: `//~ ERROR cannot borrow `list[_].next` as mutable`.
