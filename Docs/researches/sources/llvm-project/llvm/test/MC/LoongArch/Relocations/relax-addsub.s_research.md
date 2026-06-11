# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relax-addsub.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relax-addsub.s`
Purpose: checks when symbolic differences in `.data` remain absolute and when they must become `ADD/SUB` relocation pairs because alignment or a relaxable instruction makes the distance variable. Important symbols are `.L1`-`.L4`, the `call36 foo`, the `.align 4`, and mixed `.byte`/`.short`/`.word`/`.dword`/`.uleb128` consumers. Role: regression coverage for relaxation-aware expression classification. Study note: this is a central file for understanding when LoongArch stops folding label differences at assembly time.
