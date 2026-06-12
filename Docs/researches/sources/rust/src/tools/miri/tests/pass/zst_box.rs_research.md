# Research: sources/rust/src/tools/miri/tests/pass/zst_box.rs

## Purpose
This smoke test checks boxed zero-sized values allocate or behave according to Rust/Miri expectations.

## Important APIs/data structures
Important API surface is `Box` construction and use of a ZST from `main`. File-local definitions include `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
The file has no notable external imports; it relies primarily on core language constructs and the surrounding test harness.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: the main risk is weakening assertions so the file still runs but no longer guards the original regression.

## Test/build signals
Build signal is the Miri pass-test harness: the program should compile and execute to completion with assertions intact.
