# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z13.s

Source group: `group-006945-e28199b0f853`
Grouped report: `Docs/researches/groups/group-006945-e28199b0f853_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z13.s`
- **Purpose:** z/OS-specific negative mnemonic-availability test for `-triple s390x-ibm-zos -mcpu=z13` and `arch11`.
- **Important configuration:** Uses HLASM-style comment markers (`*`) instead of `#`, matching z/OS assembler syntax. `CHECK-COUNT-6` asserts six consecutive `invalid instruction` diagnostics per condition-code suffix family.
- **Key coverage:** Rejects z/OS conditional-load/store mnemonic aliases with suffixes like `he`, `le`, `lh`, `nhe`, `nle`, `nlh` across `loch*`, `locgh*`, `locfh*`, and `stocfh*` forms.
- **Dependencies:** z/OS dialect parsing in LLVM MC, SystemZ mnemonic tables for platform-specific aliases, FileCheck count matching.
- **Integration role:** Guards the z/OS-specific mnemonic namespace so newer alias spellings do not leak into z13/arch11 targets.
- **Risks:** These are pure mnemonic-availability checks, so they are sensitive to alias-table changes but not operand validation. Because many instructions differ only by suffix, accidental typo or copy/paste errors are hard to spot.
- **Study notes:** This file is useful for understanding that z/OS has extra mnemonic forms beyond Linux/SystemZ syntax, and those aliases are CPU-level gated separately from core instruction encodings.
