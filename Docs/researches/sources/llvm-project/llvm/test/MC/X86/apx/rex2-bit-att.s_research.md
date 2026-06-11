# Research: sources/llvm-project/llvm/test/MC/X86/apx/rex2-bit-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/rex2-bit-att.s`
Concentrated REX2 bitfield test using `lea` and one `imul` to isolate `R`, `X`, `B`, `W`, and `M` effects, including SIB corner cases and the full `r16-r31` range. This is a key binary-tooling file because it maps specific prefix-bit toggles to exact output bytes; risk is that it does not pair with disassembly or diagnostics.
