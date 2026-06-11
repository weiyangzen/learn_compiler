# Research: sources/llvm-project/llvm/tools/llvm-link/CMakeLists.txt

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-link/CMakeLists.txt`
- Purpose: build recipe for `llvm-link`.
- Important symbols/config: `LLVM_LINK_COMPONENTS` pulls in `BinaryFormat`, bitcode reader/writer, `Core`, `IRReader`, `Linker`, `Object`, `Support`, `TransformUtils`, `IPO`; `DEPENDS intrinsics_gen`.
- Dependencies: standard LLVM CMake helpers `add_llvm_tool` and `setup_host_tool`.
- Integration role: declares the executable and host-tool wiring used by cross-builds/bootstraps.
- Risks: missing link component updates will surface as unresolved symbols rather than local compile errors.
- Study notes: `TransformUtils`/`IPO` are needed because CLI supports internalization and ThinLTO-style import testing, not just plain linking.
