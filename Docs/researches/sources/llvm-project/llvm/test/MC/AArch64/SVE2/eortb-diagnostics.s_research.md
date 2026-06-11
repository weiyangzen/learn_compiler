# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/eortb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eortb-diagnostics.s`
Purpose: negative parser/validator coverage for `eortb`. It checks invalid mixed element widths and the special hazard rule forbidding `eortb` after predicated `movprfx`, using exact FileCheck matches on diagnostic text. Integration role is assembler semantic validation, not encoding; risk is tight coupling to precise error wording and line-number-relative checks. Study note: the file makes the MOVPRFX rule explicit: predicated prefix yields “unpredictable,” and the suggested fix is unpredicated `movprfx`.
