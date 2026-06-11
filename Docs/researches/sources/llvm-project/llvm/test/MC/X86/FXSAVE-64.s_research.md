# Research: sources/llvm-project/llvm/test/MC/X86/FXSAVE-64.s

Source group: `group-006953-8ca9a201aa5f`
Grouped report: `Docs/researches/groups/group-006953-8ca9a201aa5f_research.md`

## `sources/llvm-project/llvm/test/MC/X86/FXSAVE-64.s`
Purpose: x86-64 encoding regression for `fxsave`/`fxrstor` without the explicit `64` mnemonic suffix.

Important symbols/configuration: `-triple x86_64-unknown-unknown`. It covers absolute disp32 memory syntax, base-only, base+index, base+index*4, and signed `disp8` `±64`. Encodings remain legacy `0F AE /0` and `/1` without a `REX.W` prefix.

Dependencies: LLVM X86 MC 64-bit address encoding rules and `FileCheck`.

Integration role: ensures the assembler emits the ordinary 64-bit-mode forms of FXSAVE/FXRSTOR with correct ModRM/SIB/displacement bytes, which matters for context-switch/runtime code generation and instruction-byte fidelity in tooling.

Risks: easy to confuse with `fxsave64`/`fxrstor64`; this file specifically verifies the non-`REX.W` forms, so a future refactor that folds the forms together could regress subtle opcode-prefix selection.

Study notes: contrast this file with `FXSAVE64-64.s`; the operand shapes are nearly identical, but this file lacks the leading `0x48`.
