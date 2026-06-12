# Research: sources/nasm/nsis/getpearch.pl

## Purpose
Reads a PE executable header and emits NSIS `!define` lines for architecture, bitness, and installation directory variable.

## Important APIs/Data Structures
Uses `%archnames` to map PE machine IDs to architecture names. Emits `ARCH`, `BITS`, and `GLOBALINSTDIR` definitions.

## Control Flow
Opens the input, validates `MZ`, reads PE header offset at `0x3c`, validates `PE\0\0`, reads machine type, seeks through COFF optional-header metadata, reads PE32/PE32+ magic, and prints installer definitions for 32- or 64-bit binaries.

## Dependencies
Requires Perl with byte semantics and a PE-format input file. It is designed for NSIS build scripting.

## Integration Points
Used by Windows installer generation to derive architecture-specific variables from the built executable rather than duplicating configuration.

## Risks
Returns exit code 0 for non-MZ files but exit 1 for many malformed PE cases, which callers must interpret correctly. It only recognizes PE32 and PE32+ optional header magics.

## Test/Build Signals
Run against known x86 and x64 PE files and verify emitted `ARCH`, `BITS`, and `GLOBALINSTDIR`. Malformed PE fixtures should fail predictably.
