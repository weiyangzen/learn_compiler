# Research: sources/newlib-cygwin/newlib/libc/machine/ft32/stpcmp.S

## Purpose
Despite its filename, defines a minimal FT32 `strlen` wrapper using the `strlen.b` instruction.

## Important APIs/Data Structures
Exports `strlen` and sets its function size. It uses `$r0` as both input pointer and result length via `strlen.b $r0,$r0`.

## Control Flow
The function executes one target string-length instruction and returns.

## Dependencies
Depends on FT32 `strlen.b` instruction and assembler syntax.

## Integration Points
This file is not listed in the FT32 `Makefile.inc` in this group, so it may be dead, legacy, or included by another build path outside this source list.

## Risks
The filename/function mismatch is a maintenance risk and can confuse build integration. If built with `strlen.S`, it would duplicate the `strlen` symbol.

## Test/Build Signals
Build-system inspection should confirm whether it is intentionally excluded. If assembled alone, basic `strlen` tests should pass.
