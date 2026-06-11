# Research: sources/llvm-project/llvm/lib/Transforms/ObjCARC/CMakeLists.txt

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/CMakeLists.txt`
- Purpose: defines the `LLVMObjCARCOpts` component library build.
- Important symbols/config: compiles ARC core/opts/expand/contract plus dependency/provenance helpers; depends on `intrinsics_gen`; links against `Analysis`, `Core`, `Support`, `TargetParser`, and `TransformUtils`.
- Dependencies/integration: exposes headers under `${LLVM_MAIN_INCLUDE_DIR}/llvm/Transforms`; component name is `ObjCARC`.
- Risks/study notes: this file is the authoritative visible boundary for which ObjCARC sources belong to the library in this subset.
