# Research: sources/yasm/libyasm/tests/opt-align3.asm

## Purpose

`opt-align3.asm` tests a denser alignment optimization case with several conditional jumps, an unconditional jump, and multiple target labels.

## Important APIs/Data Structures

It uses `je` to `label1a/b/c`, `jmp label1d`, `align 4`, TIMES NOP blocks, and labels distributed before a final large NOP region.

## Control Flow

The optimizer sizes four early branches that land at different offsets after an alignment boundary and subsequent padding, then checks a later conditional jump to `label2`.

## Dependencies

It depends on branch expansion, label offset resolution, alignment offset setters, TIMES bytecodes, and interval-tree span propagation.

## Integration Points

The fixture is a high-signal regression test for `yasm_object_optimize()` across multiple overlapping dependency intervals.

## Risks

Different target labels close to each other can expose off-by-one or stale-offset errors. Alignment may hide an expansion if not propagated to all spans.

## Test and Build Signals

The expected `.hex` output should show a stable mix of short/near branches and correct alignment bytes.
