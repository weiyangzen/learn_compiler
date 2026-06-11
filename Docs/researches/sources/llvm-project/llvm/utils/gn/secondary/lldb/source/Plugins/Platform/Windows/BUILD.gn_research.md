# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/Platform/Windows/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/Platform/Windows/BUILD.gn`
Builds the Windows platform plugin. It is smaller than POSIX/macOS variants and depends on Breakpoint/Core/Host/gdb-server platform support/Target; study should note it still reaches into source internals through `//lldb/source`.
