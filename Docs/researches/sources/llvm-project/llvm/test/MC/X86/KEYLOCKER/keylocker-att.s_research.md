# Research: sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/keylocker-att.s

Source group: `group-006955-afc0286c05bc`
Grouped report: `Docs/researches/groups/group-006955-afc0286c05bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/keylocker-att.s`
- Purpose: 32-bit AT&T syntax encoding test for Intel Key Locker instructions.
- Important configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding`; checks textual disassembly plus raw bytes.
- Important symbols/patterns: covers `aesdec128kl`, `aesdec256kl`, `aesenc128kl`, `aesenc256kl`, `encodekey128`, `encodekey256`, `loadiwkey`, and the wide forms `aesdecwide*kl` / `aesencwide*kl`; addressing tests include scaled-index, base-only, absolute, positive/negative displacements.
- Dependencies: relies on MC recognition of Key Locker mnemonics and 32-bit addressing encodings.
- Integration role: backend feature test for newer crypto opcodes and their operand forms, including instructions with implicit destinations versus explicit XMM operands.
- Risks: these instructions are niche and opcode-dense, so regressions are likely during tablegen/opcode-map refactors; wide/non-wide forms are especially easy to confuse.
- Study notes: good reference for how LLVM spells Key Locker in AT&T syntax and how closely related mnemonics differ only by opcode byte.
