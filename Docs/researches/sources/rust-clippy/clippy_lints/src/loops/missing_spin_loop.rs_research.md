# Research: sources/rust-clippy/clippy_lints/src/loops/missing_spin_loop.rs

## Purpose
This file implements `MISSING_SPIN_LOOP`, warning on empty busy-wait loops over atomic operations and suggesting a spin-loop hint.

## Important APIs/data structures
The entry point is `check(cx, cond, body)`. Helper `unpack_cond` strips blocks, unary expressions, and binary conditions to locate the atomic method call most relevant to the spin wait.

## Control flow
The checker requires an empty while-loop body. It unpacks the condition and then looks for method calls named `load`, `compare_exchange`, or `compare_exchange_weak` on a receiver whose type has the `Atomic` diagnostic item. If `std_or_core(cx)` is available, it suggests replacing the empty body with `{ std::hint::spin_loop() }` or the corresponding `core` path.

## Dependencies
The module depends on HIR block and expression matching, diagnostic item type checks through `MaybeDef`, `std_or_core`, and simple `span_lint_and_sugg` diagnostics.

## Integration points
`loops/mod.rs` invokes this for every while loop. It specifically handles empty `while` loops, while `empty_loop` handles empty `loop {}`.

## Risks
The condition unpacking is heuristic and favors method calls in binary expressions. It does not handle `while let` or match-based spin loops, as documented by the lint. The suggestion assumes adding a spin hint is preferable to blocking or more advanced synchronization.

## Test/build signals
Tests should cover `AtomicBool::load`, compare-exchange variants, negated and binary conditions, non-atomic method calls with same names, non-empty bodies, `std` and `core` paths, and macro contexts.
