# Research: sources/nasm/test/subsection.asm

## Purpose
Mach-O subsection_by_symbol regression for global, static, and local-style labels under Mach-O pragmas.

## Important APIs/Data Structures
%pragma macho subsections_via_symbols, gprefix, lprefix, BITS 32, global, static, and jmp labels.

## Control Flow
Defines four labels and emits jumps among all of them so relocation/subsection behavior is exercised.

## Dependencies
Depends on NASM Mach-O output backend and pragma handling.

## Integration Points
Used when assembling Mach-O tests that need symbol-level subsection splitting.

## Risks
Prefix pragmas and static symbol treatment can affect relocation names and subsection boundaries.

## Test/Build Signals
Object-output comparison or successful Mach-O assembly indicates correct integration.
