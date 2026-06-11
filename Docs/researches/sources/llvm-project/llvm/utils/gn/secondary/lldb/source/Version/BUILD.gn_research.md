# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Version/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Version/BUILD.gn`
Builds LLDB version-reporting support and generates `VCSVersion.inc`. It exports generated version headers publicly and depends on clang build config so `Version.cpp` can see clang version headers.
