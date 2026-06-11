# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/relocations.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/relocations.s`
- Purpose/coverage: positive relocation/fixup test for MIPS64r6 PC-relative forms like `lapc`, `beqc`, `bnec`, `beqzc`, `bnezc`, `balc`, `bc`, `aluipc` with `%pcrel_hi`, `addiu` with `%pcrel_lo`, `ldpc`, `lwpc`, `lwupc`, `jialc`, and `jic`.
- Notes: Depends on both `llvm-mc` printer output and object-file relocation inspection via `llvm-readobj -r`. This file is central ABI/binary-tooling coverage because it ties source syntax to exact fixup kinds and ELF relocation records, including `bar-4` addends for branch-style relocations.
