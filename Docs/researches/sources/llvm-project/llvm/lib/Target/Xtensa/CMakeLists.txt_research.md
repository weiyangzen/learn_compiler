# Research: sources/llvm-project/llvm/lib/Target/Xtensa/CMakeLists.txt

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/CMakeLists.txt`
Top-level build definition for the Xtensa backend. It drives TableGen generation for matcher/writer/calling-conv/isel/disassembler/instr-info/emitter/register-info/SD-node/subtarget files, defines the `XtensaCodeGen` target with its core source set, and adds `AsmParser`, `Disassembler`, `MCTargetDesc`, and `TargetInfo` subdirectories. Study note: `XtensaCommonTableGen` is the shared generated-artefact target that other Xtensa subcomponents depend on.
