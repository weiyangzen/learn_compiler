# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/locstats-for-absctract-origin-vars.yaml

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/locstats-for-absctract-origin-vars.yaml`
Purpose: stress-tests location statistics for abstract-origin variables and parameters across multiple inlined subroutines, including missing locations and empty exprlocs. Important symbols are many `DW_TAG_inlined_subroutine`, `DW_AT_abstract_origin`, `DW_TAG_formal_parameter`, `DW_TAG_variable`, and a lexical-block case, with checks for processed count and 0%/100% coverage buckets. Dependencies are `yaml2obj` and dwarfdump statistics traversal over abstract/concrete DIE relationships. Integration role is correctness coverage for inlining-aware variable accounting. Risk/study note: this is one of the densest handwritten DWARF graphs in the subset and highly sensitive to offset consistency.
