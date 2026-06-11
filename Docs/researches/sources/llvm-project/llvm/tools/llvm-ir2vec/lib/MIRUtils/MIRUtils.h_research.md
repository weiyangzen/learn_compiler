# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/lib/MIRUtils/MIRUtils.h

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/lib/MIRUtils/MIRUtils.h`
Purpose: public interface for MIR embedding support. Main symbols are `MIRRelationType`, `MIR2VecTool`, and `MIRContext`; dependencies include MIR parser/codegen types and `Common.h`. Integration role: packages the target-machine/module/MMI lifetime model for the CLI; the most important study note is the destruction-order warning on `MIRContext`, since later members hold references into earlier ones.
