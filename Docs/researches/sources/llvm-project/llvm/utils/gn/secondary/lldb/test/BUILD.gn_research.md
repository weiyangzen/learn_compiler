# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/test/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/test/BUILD.gn`
Defines LLDB’s lit config generation for top-level/API/Shell/Unit suites, emits helper init files, gathers test prerequisites, and wires `check-lldb`. Important knobs include explicit Python/tool paths, module-cache directories, many hardcoded disabled features (Python/LUA/LZMA/MTE/etc.), and host-dependent `SHLIBDIR`; risks are high because many values are stubbed or TODO-marked, and the file mirrors substantial CMake behavior manually.
