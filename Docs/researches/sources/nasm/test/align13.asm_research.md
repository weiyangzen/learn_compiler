# Research: sources/nasm/test/align13.asm

## Purpose
`align13.asm` tests non-power-of-two `align 13` behavior without smart alignment enabled.

## Important APIs/Data Structures
The fixture uses `bits 32`, repeated `inc eax`, several `align 13` directives, and metadata for `-O0` and `-Ox` binary outputs.

## Control Flow
The emitted code is linear. Alignment directives insert padding or no-ops between `inc eax` instructions, with one consecutive `align 13` intended to do nothing once already aligned.

## Dependencies
It depends on NASM alignment directive semantics, padding generation, optimization-level behavior, and flat binary output.

## Integration Points
The harness compares `align13.bin`, stdout, and stderr for unoptimized and optimized modes.

## Risks
Non-power-of-two alignment is an edge case; changing policy or diagnostics can alter either output bytes or stderr. Consecutive alignment behavior is a specific regression point.

## Test/Build Signals
Passing signals are stable binaries for both optimization levels and expected diagnostics for non-power-of-two alignment.
