# Research: sources/llvm-project/llvm/test/MC/LoongArch/Misc/cfi-advance.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Misc/cfi-advance.s`
Purpose: validates DWARF CFI location advances around a relaxable `call36` plus alignment padding. Key symbols are the `.cfi_def_cfa_offset` directives, `.rela.eh_frame` relocations, and the extra `ADD/SUB` relocation pairs emitted under `+relax`. Integration role: ties LoongArch relaxation behavior to correct `.eh_frame` bookkeeping. Risk/study note: this guards a fragile interface between MC relaxation and DWARF frame encoding.
