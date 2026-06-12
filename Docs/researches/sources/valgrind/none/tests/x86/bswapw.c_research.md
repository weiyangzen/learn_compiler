# Research: sources/valgrind/none/tests/x86/bswapw.c

## Purpose
Tests the operand-size-prefixed 16-bit form of `bswap` across general registers.

## Important APIs/Data Structures
`GO16` macro, inline `.byte 0x66` plus `bswapl`, and register save/restore through push/pop are the important constructs.

## Control Flow
`main` invokes `GO16` for EAX, EBX, ECX, EDX, ESI, and EDI with known values, printing the resulting 32-bit word each time.

## Dependencies
Depends on 32-bit x86 inline assembly and assembler acceptance of the encoded instruction.

## Integration Points
Integrates with Valgrind x86 decoder/semantics for unusual operand-size forms.

## Risks
The EBP variant is skipped because of compiler constraints. Behavior of prefixed `bswap` is obscure and architecture-specific.

## Test/Build Signals
Expected stdout is six deterministic hexadecimal result lines.
