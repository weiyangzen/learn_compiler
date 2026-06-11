# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrUAOSA.td

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrUAOSA.td`
Purpose: adds UltraSPARC Architecture 2005/2007 and Oracle SPARC Architecture 2011 extension instructions on top of the base SPARC instruction set.

Important symbols/configuration: `UA2005RegWin` models register-window management ops (`ALLCLEAN`, `INVALW`, `NORMALW`, `OTHERW`); `FourOp` models 4-register fused FP ops; `F2_56` defines compare-and-branch forms for OSA2011 `CWBCOND`/`CXBCOND`. Predicates `HasUA2005`, `HasUA2007`, `HasOSA2011` strictly gate availability.

Dependencies/integration: relies on base format classes like `F3_1`, `F3_4`, `F2_5`, `F2_6` from the included instruction-format definitions in the main SPARC TableGen flow. UA2007 FMA instructions have explicit DAG patterns mapping `any_fma` and sign variants to machine instructions, so ISel can exploit them when the feature is enabled.

Risks: only UA2007 gets lowering patterns; OSA2011 FP multiply-add variants are defined asm/MC-side but not visibly selected here from generic DAGs. Sign-sensitive FMA patterns are pattern-order-sensitive and may miss semantically equivalent forms not written exactly as `fneg(any_fma(...))`.

Study notes: this file is small but important for feature deltas. Focus on which instructions are merely encodable versus actually pattern-selected.
