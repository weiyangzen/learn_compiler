# Research: sources/llvm-project/llvm/test/MC/X86/INVPCID-64.s

Source group: `group-006955-afc0286c05bc`
Grouped report: `Docs/researches/groups/group-006955-afc0286c05bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/INVPCID-64.s`
- Purpose: 64-bit counterpart to the 32-bit `invpcid` encoding test.
- Important configuration: `llvm-mc -triple x86_64-unknown-unknown --show-encoding`.
- Important symbols/patterns: uses `%r15` to force REX handling, and covers absolute disp32, base, base+index*4, negative disp8, base+index, and dereference-only addressing.
- Dependencies: same LLVM MC + FileCheck path as other MC tests.
- Integration role: validates that `invpcid` picks up the required `0x44` REX prefix when extended registers are used and that 64-bit addressing encodes correctly.
- Risks: limited operand diversity; this is a focused smoke test, not a full matrix.
- Study notes: comparing with `INVPCID-32.s` is a clean way to see how x86-64 adds REX bytes while keeping the core opcode map stable.
