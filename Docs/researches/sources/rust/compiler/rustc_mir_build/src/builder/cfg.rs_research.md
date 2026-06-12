# Research: sources/rust/compiler/rustc_mir_build/src/builder/cfg.rs

## Purpose
This file contains low-level helper routines for constructing MIR control-flow graph blocks, statements, assignments, fake reads, coverage span markers, and terminators.

## Important APIs/data structures
All APIs are methods on `CFG<'tcx>`. `block_data` and `block_data_mut` access `BasicBlockData`. `start_new_block` and `start_new_cleanup_block` allocate normal or cleanup blocks. `push`, `push_assign`, `push_assign_constant`, `push_assign_unit`, `push_fake_read`, `push_place_mention`, and `push_coverage_span_marker` append statements. `terminate` sets a block terminator, and `goto` is a convenience wrapper for `TerminatorKind::Goto`.

## Control flow
The builder appends blocks to the `basic_blocks` `IndexVec`. Cleanup blocks are normal blocks with `is_cleanup` set. Statement helpers construct a `StatementKind` and delegate to `push`. `push_assign_unit` creates a zero-sized unit `ConstOperand` using `tcx.types.unit`. `terminate` asserts the block has no existing terminator before setting one. `goto` delegates to `terminate`.

## Dependencies
The file depends on MIR core data structures from `rustc_middle::mir`, `TyCtxt` for unit constants, and tracing for debug logs.

## Integration points
Higher-level MIR builder modules use this as the common mutation layer for CFG construction. Coverage lowering uses `push_coverage_span_marker`; pattern/borrow checking support uses fake reads and place mentions; block/expr lowering uses assignment and terminator helpers.

## Risks
Double-terminating a block is caught only by debug assertion, so release builds rely on caller discipline. Statement source info must be supplied correctly by callers. Cleanup block marking must happen before consumers classify unwind paths.

## Test/build signals
Signals include MIR validation errors for unterminated or double-terminated blocks, incorrect cleanup classification, wrong unit assignments, fake-read regressions in borrow checking, and coverage span-marker tests.
