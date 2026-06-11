# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmin.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmin.s`
Positive MC coverage for `stfmin`/`stbfmin` and `*l` variants, spanning legal widths and stack/base address encodings. The round-trip and `<unknown>` checks keep encoder and disassembler in sync under LSFE feature gating. Risk is opcode drift relative to `stfadd` and `stfmax`.
