# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/frintp-diagnostics.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintp-diagnostics.s`
This is the `frintp` negative counterpart, again constraining vector-list shape and suffix matching. It is intentionally repetitive because LLVM’s MC tests prefer one mnemonic per file when locking opcode-specific diagnostics. The main maintenance risk is keeping identical parser expectations synchronized across the `frint*` family.
