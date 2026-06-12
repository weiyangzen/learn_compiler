# Research: sources/newlib-cygwin/libgloss/m68k/cpu32bug.h

## Purpose

Defines CPU32BUG monitor command constants used after `trap #15` instructions.

## Important APIs and Data Structures

Declares assembler constants for input, output, timer, return, string compare, arithmetic, and vector-change operations such as `INCHR`, `INSTAT`, `OUTCHR`, `OUTSTR`, `OUTLN`, and `RETURN`.

## Control Flow

The header has no runtime flow; assembly sources include it so the word after `trap #15` selects the desired monitor service.

## Dependencies

Depends on CPU32BUG command numbering and assembly preprocessing.

## Integration Points

Used by `cpu32bug.S` to implement monitor-backed console and termination operations.

## Risks

Wrong numeric constants call the wrong monitor service. The file is assembly-style, not a conventional C enum header.

## Test and Build Signals

Signals include successful assembly and correct command words in disassembly after trap instructions.
