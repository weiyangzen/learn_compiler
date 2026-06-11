# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z14.s

Source group: `group-006945-e28199b0f853`
Grouped report: `Docs/researches/groups/group-006945-e28199b0f853_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z14.s`
- **Purpose:** Minimal z/OS negative test for `z14`/`arch12`, ensuring several branch-condition alias mnemonics are still invalid.
- **Important configuration:** Same z/OS `llvm-mc` + `FileCheck` stderr pattern; each case expects `error: invalid instruction`.
- **Key coverage:** Rejects `binle`, `binhe`, `bilh`, `binlh`, `bihe`, `bile`.
- **Dependencies:** z/OS mnemonic parser and alias tables.
- **Integration role:** Small regression guard around branch alias introduction timing on z/OS.
- **Risks:** Low structural coverage; if alias behavior changes more broadly, this file may only catch a narrow slice.
- **Study notes:** This is essentially a spot-check file, unlike the broader Linux negative suites.
