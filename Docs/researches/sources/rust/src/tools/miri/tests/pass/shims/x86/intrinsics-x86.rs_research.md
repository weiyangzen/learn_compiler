# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86.rs

## Purpose
This pass test checks baseline x86/x86_64 arithmetic-with-carry intrinsics exposed through `core::arch`.

## Important APIs/data structures
Important APIs are architecture-selected `arch::_addcarry_u64`, `arch::_subborrow_u64`, and small `adc`/`sbb` wrappers guarded by target cfgs. File-local definitions include `adc`, `sbb`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `adc`, `sbb`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use core::arch::x86 as arch;`, `use core::arch::x86_64 as arch;`, `use core::arch::x86_64 as arch;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; target-specific flags and cfgs must remain aligned with the intended architecture.

## Test/build signals
Build signal is the Miri pass-test harness: the program should compile and execute to completion with assertions intact.
