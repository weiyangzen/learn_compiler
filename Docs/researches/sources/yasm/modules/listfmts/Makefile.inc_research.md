# Research: sources/yasm/modules/listfmts/Makefile.inc

## Purpose
This Automake include distributes and includes the NASM listing-format make fragment.

## Important APIs/Data Structures
It appends `modules/listfmts/nasm/Makefile.inc` to `EXTRA_DIST` and includes that file.

## Control Flow
The parent makefile includes this fragment, then this fragment includes the NASM list-format fragment so its source/module registrations take effect.

## Dependencies
It depends on Automake variables and the nested NASM make include.

## Integration Points
This is the Automake aggregation point for listing-format modules.

## Risks
If a list-format implementation is added but not included here, Automake builds will not compile or register it.

## Test/Build Signals
Automake builds should process the nested NASM include and compile `nasm-listfmt.c`.
