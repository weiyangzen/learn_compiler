# Research: sources/mold/src/relocatable.cc

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/src/relocatable.cc`
Implements `-r/--relocatable` as a separate, simplified pipeline because combined-object output differs materially from executable/DSO linking. Key flow is `combine_objects`, which creates merged output sections, relocatable-specific synthetic sections, propagates unresolved undefs with `r_claim_unresolved_symbols`, builds relocation and COMDAT-group sections, assigns file offsets with `r_set_osec_offsets`, and writes the result. It depends on generic section/symtab machinery from `mold.h` but skips runtime-oriented phases; main risk is GNU ld compatibility around COMDAT preservation, relocation index rewriting, and section layout semantics.
