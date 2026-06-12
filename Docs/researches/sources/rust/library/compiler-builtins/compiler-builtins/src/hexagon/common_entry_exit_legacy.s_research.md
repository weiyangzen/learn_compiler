# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/common_entry_exit_legacy.s

## Purpose
This assembly file provides legacy Hexagon common entry/exit helpers for saving and restoring callee-saved register ranges.

## Important APIs/Data Structures
It defines symbols such as `__save_r27_through_r16`, `__save_r27_through_r18`, `__save_r27_through_r20`, `__save_r27_through_r22`, `__save_r27_through_r24`, and multiple `__restore_r27_through_*` deallocating variants.

## Control Flow
Save helpers use fallthrough tail-call macros to progressively save smaller high-register ranges. Restore helpers load register pairs from `fp` offsets, optionally restore `lr`, deallocate frames, and return or sibling-call through `lr`.

## Dependencies
It depends on common Hexagon function macros and Hexagon frame/register pair instructions.

## Integration Points
Included by `hexagon.rs`, it supports legacy Hexagon ABI/runtime expectations alongside ABI1 and ABI2 helper files.

## Risks
Legacy naming and range direction differ from ABI2 helpers, so confusing register ranges can corrupt state. Fallthrough label boundaries must remain correct for symbol sizes and call targets.

## Test/Build Signals
Hexagon assembly build/link success checks symbol syntax and availability. Runtime validation is indirect through any Hexagon code needing legacy helpers.
