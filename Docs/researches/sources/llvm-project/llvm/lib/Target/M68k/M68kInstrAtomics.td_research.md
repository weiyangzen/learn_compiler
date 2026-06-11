# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kInstrAtomics.td

Source group: `group-006526-2b570c5f78d1`
Grouped report: `Docs/researches/groups/group-006526-2b570c5f78d1_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrAtomics.td`
- Purpose: TableGen patterns for atomic loads/stores and CAS-based compare-and-swap instructions.
- Important symbols/configuration: generic `atomic_load_*` and `atomic_store_*` are mapped to ordinary `MOV` forms for several addressing modes. `CAS*` instruction classes (`MxCASARIOp`, `MxCASARIDOp`, `MxCASARIIOp`, `MxCASALOp`) are emitted only under `AtLeastM68020`.
- Dependencies: depends on generic atomic SDPatternOperator names, M68k memory/register operand classes, and move instructions defined in `M68kInstrData.td`.
- Integration role: matches the lowering policy in `M68kISelLowering.cpp`, where plain atomic loads/stores are legal enough to become moves, while compare-and-swap is legal only on newer subtargets and other RMW operations are expanded or lowered via libcalls/CmpXChg paths.
- Risks: only CAS has explicit instruction coverage here; there is no native RMW family in this file, so atomic completeness depends heavily on the lowering/libcall strategy. Addressing-mode coverage is selective, and absolute/memory-mode differences matter for pattern reachability.
- Study notes: read this together with `setOperationAction` and `shouldExpandAtomicRMWInIR()` in the lowering file; the file is small because most atomic policy lives outside TableGen.
