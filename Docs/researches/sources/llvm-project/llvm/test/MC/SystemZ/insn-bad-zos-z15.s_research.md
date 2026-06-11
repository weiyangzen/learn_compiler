# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z15.s

Source group: `group-006945-e28199b0f853`
Grouped report: `Docs/researches/groups/group-006945-e28199b0f853_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z15.s`
- **Purpose:** z/OS negative mnemonic test for `z15`/`arch13`, focused on `selr*`/`selfhr*`/`selgr*` conditional-select alias families.
- **Important configuration:** `CHECK-COUNT-3` groups three invalid-instruction diagnostics per suffix family.
- **Key coverage:** Rejects `nle`, `nhe`, `nlh`, `lh`, `he`, `le` suffixed select-register aliases.
- **Dependencies:** z/OS dialect mnemonic tables and FileCheck count semantics.
- **Integration role:** Prevents unsupported z/OS select-alias mnemonics from being accepted too early on z15-era targets.
- **Risks:** Like the other z/OS alias files, it only validates recognition, not operand semantics. The repetitive structure is easy to maintain but easy to mis-edit.
- **Study notes:** Compare with `insn-bad-zos-z13.s` and `insn-bad-zos-z196.s`; together they show a matrix of z/OS-only alias gating by CPU generation.
