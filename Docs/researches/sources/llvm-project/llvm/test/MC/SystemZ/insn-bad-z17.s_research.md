# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z17.s

Source group: `group-006945-e28199b0f853`
Grouped report: `Docs/researches/groups/group-006945-e28199b0f853_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z17.s`
- **Purpose:** Negative MC test for `-mcpu=z17`, focused less on facility absence and more on operand-shape/range validation for instructions that are otherwise available at this CPU level.
- **Important configuration:** Same `not llvm-mc` + `FileCheck` stderr pattern as other MC tests. Every block pairs one instruction family with several invalid forms.
- **Key coverage:** `cal/calg/calgf` reject indexed addressing and 12-bit displacement overflow; `kimd/klmd` reject invalid immediates; `lx*`, `llx*`, and `pfcr` validate signed displacement limits and non-indexed addressing; vector and packed-decimal instructions such as `vcvbq`, `vcvdq`, `vd*`, `vdl*`, `veval`, `vr*`, `vrl*`, `vtp`, `vtz` validate nibble/byte/immediate ranges.
- **Dependencies:** SystemZ instruction definitions for z17, operand-class/range checkers, and FileCheck’s sequential error matching.
- **Integration role:** Acts as a “newest architecture sanity” negative suite: once feature gating is removed, operand validation still has to remain strict.
- **Risks:** Because the file assumes these instructions are recognized on z17, a feature-table regression could flip failures from `invalid operand` to `instruction requires ...`, changing test intent. Immediate-boundary values are easy to mistype and hard to audit by inspection.
- **Study notes:** Compared with `insn-bad-z16.s`, this file is useful for separating “unsupported instruction” behavior from “supported mnemonic, bad operands” behavior.
