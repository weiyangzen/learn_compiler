# Research: sources/llvm-project/llvm/test/MC/X86/INVPCID-32.s

Source group: `group-006955-afc0286c05bc`
Grouped report: `Docs/researches/groups/group-006955-afc0286c05bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/INVPCID-32.s`
- Purpose: verifies 32-bit encoding of `invpcid`.
- Important configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding`; checks only encoder output.
- Important symbols/patterns: covers indexed, absolute, base+disp, base+index, and dereference-only memory operands, always paired with `%eax`; the opcode bytes are fixed under `0x66 0x0f 0x38 0x82`.
- Dependencies: LLVM MC X86 parser/encoder and FileCheck.
- Integration role: isolates one architectural instruction so backend changes to ModRM/SIB or operand typing for `invpcid` are caught without noise from unrelated instructions.
- Risks: narrow register coverage means this file mainly protects addressing-mode correctness, not the full register-space behavior.
- Study notes: the test shows `invpcid` is modeled as memory source plus GPR destination/control operand in LLVM’s AT&T syntax for i386.
