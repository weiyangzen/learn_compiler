# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/missing_spin_loop.rs

## Purpose
This file implements `MISSING_SPIN_LOOP`, warning on empty busy-wait loops around atomic operations and suggesting `core/std::hint::spin_loop()`.

## Important APIs/Data Structures
The main API is `check(cx, cond, body)`. The helper `unpack_cond` recursively removes blocks, unary operators, and binary wrappers to find the atomic method call relevant to the spin condition.

## Control Flow
The check requires an empty block body. It extracts a method call from the condition and accepts atomic `load`, `compare_exchange`, or `compare_exchange_weak` calls where the callee type is the `Atomic` diagnostic item. If `std_or_core(cx)` can identify an import root, it suggests replacing `{}` with `{ core::hint::spin_loop() }` or the `std` equivalent.

## Dependencies
It depends on HIR expression matching, diagnostic-item type checks, `std_or_core`, and machine-applicable suggestion diagnostics.

## Integration Points
Called from `loops/mod.rs` for `while` loops. It is intentionally separate from `empty_loop`, which handles plain empty `loop {}`.

## Risks
The condition unpacking is heuristic and prefers the side of a binary expression that contains a method call. It does not cover `while let` or `loop { match ... }` spin patterns.

## Test/Build Signals
Tests should include empty atomic `while` loops, non-empty bodies, unary/binary wrapped conditions, non-atomic methods with matching names, and both `std`/`core` contexts.
