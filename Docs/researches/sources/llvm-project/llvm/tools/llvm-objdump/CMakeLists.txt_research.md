# Research: sources/llvm-project/llvm/tools/llvm-objdump/CMakeLists.txt

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/CMakeLists.txt`
Build recipe for `llvm-objdump` and `llvm-otool`. It links target description/disassembler stacks plus debug/object/symbolization components, generates `ObjdumpOpts.inc` and `OtoolOpts.inc`, and compiles one driver with format-specific dump units (`COFFDump.cpp`, `ELFDump.cpp`, `MachODump.cpp`, `WasmDump.cpp`, etc.). Integration role: establishes objdump as another multi-personality tool via symlinking and optionally links `LLVMDebuginfod`/`LLVMHTTP` when not building through the unified driver. Study note: the source list is a map of per-format responsibility.
