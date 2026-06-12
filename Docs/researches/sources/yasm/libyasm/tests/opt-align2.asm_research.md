# Research: sources/yasm/libyasm/tests/opt-align2.asm

## Purpose

`opt-align2.asm` expands the alignment optimizer scenario with multiple early conditional jumps and multiple TIMES blocks.

## Important APIs/Data Structures

It uses two `je label1` instructions before padding, `align 8`, a large NOP run, `je label2`, and labels `label1`/`label2`.

## Control Flow

Assembly must track several spans crossing the same alignment point and update all affected branch distances when any bytecode changes size.

## Dependencies

It depends on the same optimizer, x86 branch, TIMES, and alignment paths as `opt-align1.asm`, with more overlapping spans.

## Integration Points

The fixture stresses interval-tree enumeration of spans affected by bytecode expansion.

## Risks

If the optimizer updates only one affected span or mishandles queue ordering, one of the early jumps may retain the wrong size.

## Test and Build Signals

The expected `.hex` output confirms all branch sizes and alignment padding after convergence.
