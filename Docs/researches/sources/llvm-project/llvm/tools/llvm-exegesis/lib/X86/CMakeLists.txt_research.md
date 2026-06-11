# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/CMakeLists.txt

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/CMakeLists.txt`
- Purpose: builds the X86 exegesis support library as `LLVMExegesisX86`.
- Important configuration: adds X86 source/binary include dirs, links `CodeGen`, `MC`, `Support`, `TargetParser`, `X86`, and `Exegesis`, and compiles `Target.cpp` plus `X86Counter.cpp`.
- Dependencies: generated tables `intrinsics_gen` and `X86CommonTableGen`.
- Integration role: packages the X86 backend that `InitializeX86ExegesisTarget()` registers.
- Study notes: the library is static and explicitly disables linking against `LLVM_DYLIB`.
