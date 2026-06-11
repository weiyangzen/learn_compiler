# Research: sources/llvm-project/llvm/tools/opt-viewer/CMakeLists.txt

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt-viewer/CMakeLists.txt`
Purpose: installs the Python/CSS `opt-viewer` tooling and defines a lightweight custom target.  
Important symbols/config: `files` list, `install(PROGRAMS ...)`, `add_custom_target(opt-viewer)`, optional `install-opt-viewer` target gated by `LLVM_ENABLE_IDE`.  
Integration/risk/study notes: packaging is file-list driven, so adding a new script requires updating this list or it will not be installed.
