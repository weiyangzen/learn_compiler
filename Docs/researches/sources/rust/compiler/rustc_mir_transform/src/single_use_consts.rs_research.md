# Research: sources/rust/compiler/rustc_mir_transform/src/single_use_consts.rs

## Purpose
`SingleUseConsts` removes temporary locals that only hold a constant and are used once, replacing the single use with the constant operand directly. It also removes never-used constant temporaries.

## Important APIs/Data Structures
The pass uses `LocationPair`, `SingleUseConstsFinder`, and `LocalReplacer`. It tracks ineligible locals, init/use locations, and locals referenced by debug info with `DenseBitSet` and `IndexVec`.

## Control Flow
`run_pass` marks arguments ineligible, visits the body to record constant assignments and single uses, then processes each eligible local with an init location. It replaces the initializer statement with `Nop`, extracts the constant operand, updates debug info if needed, and if a use location exists, replaces the single copy/move operand in that statement or terminator. Finally it calls `drop_invalid_debuginfos`.

## Dependencies
The pass depends on MIR visit/mut-visit APIs, `bug!`, and `crate::strip_debuginfo::drop_invalid_debuginfos`.

## Integration Points
It runs at `mir_opt_level > 0` and improves debug/runtime MIR readability and codegen before heavier optimizations such as GVN. It helps simplify `if CONST` and `match CONST` shapes.

## Risks
The pass deliberately limits itself to single-use constants because re-evaluating or duplicating large constants is not always beneficial. Finder fallback marks unknown local visits ineligible, preventing unsafe replacement. Debug info must be updated before the operand is consumed.

## Test/Build Signals
Signals include MIR optimization tests for constant condition temporaries, never-used constants, debug-info updates, and validation that no temporary use remains after replacement.
