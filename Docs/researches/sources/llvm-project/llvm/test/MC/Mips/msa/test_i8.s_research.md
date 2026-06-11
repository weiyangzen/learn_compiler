# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_i8.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_i8.s`
- Purpose/coverage: encoding checks for 8-bit immediate MSA ops such as `andi.b`, `bmnzi.b`, `bmzi.b`, `bseli.b`, `nori.b`, `ori.b`, `shf.*`, and `xori.b`.
- Notes: This is the main immediate-8 coverage file for byte-oriented mask/select/shuffle families. Study note: `shf.*` uses the same immediate width across lane sizes, unlike many other MSA immediate groups.
