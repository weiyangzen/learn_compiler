# Research: sources/nasm/test/align13s.asm

## Purpose
`align13s.asm` tests non-power-of-two `align 13` behavior with `%use smartalign` enabled.

## Important APIs/Data Structures
The fixture uses `%use smartalign`, `bits 32`, repeated `inc eax`, and multiple `align 13` directives. It has unoptimized and optimized test variants.

## Control Flow
The emitted instruction stream is linear. Smart alignment controls the padding sequences placed between `inc eax` instructions.

## Dependencies
It depends on NASM's `smartalign` macro package, alignment logic, optimizer settings, and flat binary output.

## Integration Points
`performtest.pl` assembles the file with `-O0` and `-Ox`, comparing `align13s.bin` and diagnostics.

## Risks
Smartalign can change padding instruction choices independently from raw alignment semantics. Non-power-of-two alignment remains sensitive to policy and warning changes.

## Test/Build Signals
Passing signals are stable smartalign padding bytes for both optimization modes and expected stdout/stderr.
