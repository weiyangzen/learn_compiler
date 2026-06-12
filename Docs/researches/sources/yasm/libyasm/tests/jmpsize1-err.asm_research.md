# Research: sources/yasm/libyasm/tests/jmpsize1-err.asm

## Purpose

`jmpsize1-err.asm` is a negative jump-size optimization fixture where forced short jumps cannot reach their targets.

## Important APIs/Data Structures

It uses labels `w`, `x`, `y`, and `z`, long runs of `nop`, inferred short/near jumps, and explicit `jmp short` instructions that should exceed short range.

## Control Flow

The optimizer initially sizes jumps, computes distances across NOP padding, expands inferred near jumps as needed, and must reject explicit short jumps to `y` and `z` when their final distances require near form.

## Dependencies

It depends on x86 jump encoding, section optimizer span thresholds in `section.c`, symbol offsets, and error/warning comparison.

## Integration Points

The fixture directly tests the span expansion algorithm and diagnostic path for user-forced instruction sizes.

## Risks

Incorrect expansion ordering can mask the forced-short error or produce different final distances. Off-by-one errors near the signed 8-bit branch limit are likely in this kind of fixture.

## Test and Build Signals

The expected signal is matching `.errwarn` diagnostics and assembly failure rather than a valid `.hex` output.
