# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilerw-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilerw-diagnostics.s`
Negative test for `whilerw`. It rejects `sp`, mixed `x`/`w` widths, and even `w0,w0`, implying the mnemonic specifically requires 64-bit scalar sources.

Integration role: assembler operand-class enforcement for a less common while-instruction form. Study note: unlike `whilege/gt/hi/hs`, there is no separate predicate-format check here.
