# Research: sources/valgrind/none/tests/ppc64/opcodes.h

## Purpose

`opcodes.h` provides macro helpers for hand-assembling selected Power ISA instructions whose assembler mnemonics or encodings can be problematic across assembler versions. In this file, the supported instructions are `dcbt` and `dcbtst` in the Power ISA 2.07 X-form encoding.

## Important APIs and Data Structures

- Include guard `OPCODES_H` protects the header from repeated inclusion.
- X-form field-offset macros define bit positions for opcode, `TH`, `RA`, `RB`, extended opcode, and reserved bits.
- `X20_ASM(OPCODE, TH, RA, RB, XO, RES)` builds a `.long` assembler expression from register and opcode fields.
- `X20(...)` is a convenience alias for `X20_ASM(...)`.
- `DCBT_*` and `DCBTST_*` constants define opcode, XO, and reserved-bit values for `dcbt` and `dcbtst`.
- `DCBT_S(RA, RB, TH)` and `DCBTST_S(RA, RB, TH)` build assembly strings for the two instructions.
- `ASM_DCBT(RA, RB, TH)` and `ASM_DCBTST(RA, RB, TH)` emit the encoded instruction in volatile inline assembly.

## Control Flow

The header has no runtime control flow. It expands at compile time into inline assembly that emits a `.long` directive with the calculated instruction word. Callers provide register numbers and hint values, and the macros construct the numeric encoding using left shifts and addition in assembler syntax.

## Dependencies

The macros depend on GNU-style inline assembly and an assembler that accepts `.long` expressions. They also depend on callers passing register numbers rather than register names, as documented in the comments. The field offsets are written in Valgrind's right-to-left ordering convention, so changes require careful alignment with that convention and the Power ISA encoding.

## Integration Points

`jm-insns.c` includes this header and uses it for cache-prefetch style miscellaneous instruction tests. `Makefile.am` distributes `opcodes.h` in `EXTRA_DIST`, ensuring the hand-encoding support ships with the ppc64 tests even though it is a local helper rather than an installed header.

## Risks

Encoding macros are compact but unforgiving: a wrong offset, XO value, or register-number argument emits a valid-looking but incorrect instruction word. The comments explicitly require adding future instruction formats in Power ISA definition order; ignoring that convention can make the header harder to audit. Because `.long` bypasses mnemonic validation, build success does not prove semantic correctness.

## Test/Build Signals

Build success means the assembler accepted the generated `.long` directives. Runtime signal comes from tests that execute `ASM_DCBT`/`ASM_DCBTST`-derived code and complete without illegal-instruction or decoding failures. Stable miscellaneous instruction-test output from `jm-insns` is the practical regression signal for this header.
