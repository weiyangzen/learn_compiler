# Research: sources/llvm-project/llvm/utils/TableGen/Basic/CMakeLists.txt

Source group: `group-007274-58ff72d48b92`
Grouped report: `Docs/researches/groups/group-007274-58ff72d48b92_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/CMakeLists.txt`
- Purpose: defines the minimal `LLVMTableGenBasic` object library used by `llvm-min-tablegen`.
- Important symbols/config: `LLVM_LINK_COMPONENTS` limited to `Support` and `TableGen`; sources include emitters such as `ARMTargetDefEmitter.cpp`, `Attributes.cpp`, `DirectiveEmitter.cpp`, `IntrinsicEmitter.cpp`, `RISCVTargetDefEmitter.cpp`, `RuntimeLibcallsEmitter.cpp`, `TargetFeaturesEmitter.cpp`, and support code like `CodeGenIntrinsics.cpp`.
- Dependencies/integration/risk/study notes: `target_include_directories` exports parent directory as `Basic/*`; comments explicitly constrain dependencies to keep this library small and independent of `vt_gen`; risk is accidental dependency growth breaking the “minimal tblgen” boundary.
