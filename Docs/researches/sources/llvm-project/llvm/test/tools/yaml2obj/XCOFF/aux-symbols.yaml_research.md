# Research: sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/aux-symbols.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/aux-symbols.yaml`
Purpose: comprehensive coverage of XCOFF auxiliary symbol variants (`AUX_FCN`, `AUX_CSECT`, `AUX_STAT`, `AUX_SYM`, `AUX_FILE`, `AUX_SECT`, `AUX_EXCEPT`) across 32/64-bit, including defaults, full explicit values, string-table spill for long AUX_FILE names, incompatible-architecture errors, and `NumberOfAuxEntries` under/over-specification. Integration is mainly `llvm-readobj --syms`/`--string-table`; study point: emitter pads excess aux-count with zeroed entries and aggressively separates XCOFF32-only vs XCOFF64-only aux forms.
