# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/tests.rs

## Purpose

`coverage/tests.rs` contains unit-style tests for the `InstrumentCoverage` support code, especially coverage graph construction. It builds lightweight mock MIR bodies without initializing the full compiler and verifies BCB graph shapes for representative control-flow patterns.

## Important APIs and Data Structures

- `MockBlocks` builds `IndexVec<BasicBlock, BasicBlockData>` with helper methods for calls, gotos, returns, and switches.
- `TEMP_BLOCK` marks targets that must be linked before converting to `Body`.
- `bcb(index)` creates `BasicCoverageBlock` test IDs.
- `debug_basic_blocks()`, `print_mir_graphviz()`, and `print_coverage_graphviz()` support diagnostics.
- `assert_successors()` compares expected BCB successors.
- Test bodies include straight-line-to-switch, loop, and nested-loop patterns.

## Control Flow

Each test constructs a mock MIR CFG, optionally prints Graphviz output, builds `CoverageGraph::from_mir()`, and asserts the resulting node count and successor sets. The mock builder assigns simple spans to terminators, links temporary targets, and uses `SwitchTargets` to construct branch edges. Tests are wrapped in normal Rust `#[test]` functions and avoid default MIR debug paths that require a global `TyCtxt`.

## Dependencies

The tests depend on MIR data structures, graph traits, `IndexVec`, `Idx`, `itertools::Itertools`, `rustc_span` session globals for span behavior, and the local `coverage::graph` module. They use `Body::new_cfg_only()` to avoid full MIR construction.

## Integration Points

The tests exercise `CoverageGraph` behavior used by `from_mir`, mappings, and counters. They document expected graph compression and loop handling in executable form, making them a local safety net for changes to successor filtering or chainability.

## Risks

The mock MIR is intentionally narrow and may not cover all terminator kinds, unwind behavior, yields, inline asm, duplicate switch targets, or unreachable blocks. Comments warn that default debug formatting can require unavailable compiler globals, so diagnostics must remain custom. The tests assert structural graph behavior but not final coverage counters or source mappings.

## Test and Build Signals

The documented test command is `./x.py test --keep-stage 1 compiler/rustc_mir --test-args '--show-output coverage'`. Passing tests signal that key BCB compression, branch, loop, and nested-loop behavior is stable. Failures usually indicate changed graph construction, successor filtering, or traversal order assumptions.
