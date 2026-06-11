# Research: sources/llvm-project/llvm/tools/llvm-reduce/DeltaPasses.def

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/DeltaPasses.def`
- Purpose: declarative registry of all IR and MIR delta passes.
- Key symbols/config: macro lists `DELTA_PASS_IR` and `DELTA_PASS_MIR`; entries bind user-facing pass names to reducer functions and short descriptions.
- Integration, risks, study notes: included multiple times with different macro definitions to build pass arrays. Ordering here is execution ordering in `DeltaManager.cpp`, so edits affect default reduction strategy as well as availability.
