# Research: sources/llvm-project/llvm/tools/gold/CMakeLists.txt

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/gold/CMakeLists.txt`
- Purpose: build definition for the `LLVMgold` linker plugin.
- Important configuration: only builds when `LLVM_ENABLE_PIC` and `LLVM_BINUTILS_INCDIR` are set; exports symbols file `gold.exports`; links `Linker`, `LTO`, `BitWriter`, `IPO`, `TargetParser`, and all enabled targets.
- Dependencies: GNU binutils headers, PIC-capable toolchain, LLVM plugin library infrastructure.
- Integration role: wires `gold-plugin.cpp` into a loadable linker plugin module.
- Risks: silent non-build if prerequisites are absent; plugin usefulness depends on external gold/binutils compatibility.
- Study notes: this CMake file is intentionally small because the plugin logic is self-contained in one source file.
