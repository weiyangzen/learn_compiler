# Research: sources/llvm-project/llvm/test/MC/Mips/mips-reginfo-fp64.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-reginfo-fp64.s`
- Purpose/coverage: analogous register-usage metadata test for `+msa,+fp64`, split across ELF32 (`.reginfo`) and ELF64 (`.MIPS.options`) ABIs, with both MIPS32 and MIPS64 triples.
- Integration/risk/study notes: comments highlight the changed FP64 read/write semantics and added MSA register use via `add_a.b $w26/$w27`; this is important ABI/binary-tooling coverage because section format changes with ABI even when source instructions are similar.
