# Research: sources/llvm-project/llvm/lib/Target/VE/CMakeLists.txt

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/CMakeLists.txt`
- Purpose: declares the VE backend component group, TableGen outputs, core `VECodeGen` target, and subdirectories.
- Important symbols/config: generates register/instruction/disassembler/emitter/asm-writer/asm-matcher/DAG-isel/subtarget/calling-conv artifacts; `VECodeGen` links Analysis/AsmPrinter/CodeGen/SelectionDAG/Target/etc.
- Dependencies/integration: build manifest for VE backend layering across codegen, MC, parser, disassembler, and target info.
- Risks: TableGen target names and source inventory are backend-critical; missing generated files break most VE subsystems.
- Study notes: use this as the top-level map of VE backend structure.
