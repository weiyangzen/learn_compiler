# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/API/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/API/BUILD.gn`
Builds `liblldb` as a static library on non-Windows and a shared library on Windows because `LLDB_IN_LIBLLDB` requires that shape there. It depends on most core LLDB subsystems plus generated SB language headers and exposes the SB API source set; risks are significant dependency breadth and platform-specific binary shape differences that affect embedding and symbol export.
