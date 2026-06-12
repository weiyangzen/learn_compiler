# Research: sources/rust/compiler/rustc_transmute/src/maybe_transmutable/tests.rs

## Purpose
This file tests the transmutability algorithm over tree and DFA representations, covering assumptions, byte-validity languages, safety invariants, size, references, and performance.

## Important APIs/Data Structures
The local `Representation` trait abstracts `Tree` and `Dfa` inputs. Test aliases use `layout::Tree<Def, !, !>` and `layout::Dfa<!, !>`. Expected values use `Answer`, `Reason`, and `Condition`.

## Control Flow
Tests construct synthetic layouts, run `MaybeTransmutableQuery::new(...).answer()`, and assert exact answers. Modules cover safety pruning, size extension/truncation, bool and u8 validity, uninit handling, alternative identity, DFA union, char validity ranges, nonzero types, reference conditions, and benchmarks.

## Dependencies
The tests depend on `itertools::Itertools` for powersets, the test `UltraMinimal` query context, layout constructors, and nightly `test` benchmarks.

## Integration Points
These tests are the main executable specification for `maybe_transmutable/mod.rs`, `layout/tree.rs`, and `layout/dfa.rs`. They validate both pre-DFA tree behavior and direct DFA behavior.

## Risks
The tests use minimal fake types and regions, so rustc layout conversion is mostly covered indirectly elsewhere. Exact condition ordering is asserted for references, which can make harmless ordering refactors require test updates.

## Test/Build Signals
Running the `rustc_transmute` test suite should execute these unit tests and benches where enabled. Failures identify regressions in safety assumptions, validity quantification, byte union, or reference handling.
