# Research: sources/llvm-project/llvm/test/MC/X86/apx/msrimm-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/msrimm-att.s`
Covers immediate-MS R forms `rdmsr` and `wrmsrns` in AT&T syntax with `{evex}` and APX extended registers, under 64-bit-only mode. Important details are mixed `#`/`//` comments, operand-order differences, and `ERROR-COUNT-4`; risk is limited immediates and no alternate widths.
