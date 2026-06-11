# Research: sources/llvm-project/llvm/test/MC/Mips/mt/valid.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/valid.s`
- Purpose/coverage: positive encoding suite for MT instructions including `dmt`, `emt`, `dvpe`, `evpe`, `fork`, `yield`, and raw `mftr`/`mttr` forms.
- Notes: It complements the alias file by testing the base transfer instruction directly. Study note: the checked canonical printout makes selector values and functional submodes visible (`sel`, `u`, `h`-like fields encoded as numeric operands).
