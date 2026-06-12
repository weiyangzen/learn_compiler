# Research: sources/rust/src/tools/miri/tests/pass/tag-align-dyn-u64.rs

## Purpose
This regression test checks dynamic alignment for tagged enum/record data containing `u64`.

## Important APIs/data structures
Important data structures are `Tag`, `Rec`, `mk_rec`, and `is_u64_aligned` using `std::mem` to inspect layout assumptions. File-local definitions include `Tag`, `Rec`, `mk_rec`, `is_u64_aligned`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `Tag`, `Rec`, `mk_rec`, `is_u64_aligned`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::mem;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build signal is the Miri pass-test harness: the program should compile and execute to completion with assertions intact.
