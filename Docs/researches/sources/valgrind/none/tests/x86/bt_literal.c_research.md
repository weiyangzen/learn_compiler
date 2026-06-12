# Research: sources/valgrind/none/tests/x86/bt_literal.c

## Purpose
Tests literal-bit x86 `bt`, `bts`, `btr`, and `btc` instructions in long and word register/memory forms.

## Important APIs/Data Structures
`mash_reg_L`, `mash_mem_L`, `mash_reg_W`, inline assembly with immediate bit numbers, and carry reconstruction are central.

## Control Flow
`main` iterates inputs 0 through 15, runs all three mash helpers, and prints the transformed low nibble plus reconstructed original bits.

## Dependencies
Depends on 32-bit x86 bit-test instructions and memory/register forms.

## Integration Points
Integrates with Valgrind decoder and flag semantics for immediate bit-test instructions.

## Risks
The program returns 1 despite printing deterministic output, so the harness must expect that exit status or focus on output.

## Test/Build Signals
Expected stdout is a 16-line mapping table; stderr is governed by the `.vgtest` expectations.
