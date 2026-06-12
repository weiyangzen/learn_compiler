# Research: sources/yasm/modules/objfmts/bin/tests/shr.asm

## Purpose
Tests right-shift expressions applied to labels in raw binary output.

## Important APIs/Data Structures
Uses labels `x` and `y`, expressions `x>>8` and `y>>8`, `mov` immediates, and `times 256 db 0`.

## Control Flow
Emits an instruction using the high byte of label `x`, pads 256 bytes, then emits an instruction using the high byte of label `y`.

## Dependencies
Depends on expression simplification, label address assignment, right-shift evaluation, and x86 immediate encoding.

## Integration Points
Part of bin object-format tests that validate expression handling in flat binaries.

## Risks
Shifts over relocatable labels can be mishandled if evaluated before final origin/offset assignment.

## Test/Build Signals
Passing is deterministic assembly output with the expected immediate bytes after layout.
