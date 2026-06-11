# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmul-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmul-diagnostics.s`
Purpose: negative tests for `pmul`, rejecting non-byte widths and forbidding use after either predicated or plain `movprfx`. Integration role is narrow validator coverage for polynomial multiply. Study note: this file shows `pmul` is byte-only in this form.
