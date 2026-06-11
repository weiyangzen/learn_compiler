# Research: sources/llvm-project/llvm/test/MC/RISCV/xmips-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xmips-invalid.s`
Purpose: negative tests for several MIPS-on-RISC-V vendor extensions. Important symbols/config: bad operands for `mips.pause/ehb/ihb`, `mips.pref` offset range and arity, `mips.ccmov` arity/type, load/store pair shape errors, and extension-specific gating for `Xmipscbop`, `Xmipscmov`, and `Xmipslsp`. Dependencies/integration: parser and feature gating across multiple vendor subextensions; risk/study note: covers mixed extension bundles well.
