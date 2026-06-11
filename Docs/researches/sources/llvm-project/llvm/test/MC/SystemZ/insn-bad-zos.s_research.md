# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos.s

Source group: `group-006945-e28199b0f853`
Grouped report: `Docs/researches/groups/group-006945-e28199b0f853_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos.s`
- **Purpose:** Baseline z/OS negative test for `z10`/`arch8`, asserting that a large set of newer branch/jump/compare-and-branch mnemonic aliases are unavailable.
- **Important configuration:** `CHECK-COUNT-22` is used repeatedly to validate whole families of invalid instructions under each condition-code suffix. All checks are for `error: invalid instruction`.
- **Key coverage:** Rejects `jg*` jumps, `br*`/`b*` branches, compare-and-branch forms like `crj*`, `cgrj*`, `cij*`, `cgij*`, `clrj*`, `clgrj*`, and compare/trap forms like `crt*`, `cgrt*`, `cit*`, `clgit*` for suffix families `nle`, `nhe`, `nlh`, `lh`, `he`, `le`.
- **Dependencies:** z/OS mnemonic alias tables, condition-code suffix handling, FileCheck count matching.
- **Integration role:** Serves as the broad “old z/OS target must not accept modern alias mnemonics” regression suite.
- **Risks:** Heavy reliance on counted invalid-instruction groups means a single newly-accepted alias can shift intent quickly; there is also at least one visually suspicious repeated mnemonic (`clgijnle` appears inside the `nhe` block), so copy/paste mistakes are a maintenance hazard.
- **Study notes:** This file is best viewed as a mnemonic taxonomy test. It documents how many user-facing z/OS aliases exist for condition-code branches and compare/trap instructions, and which CPU floor they require.
