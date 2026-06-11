# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/Platform/gdb-server/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/Platform/gdb-server/BUILD.gn`
Builds the remote-platform-over-gdb-server support plugin. It depends on Breakpoint/Core/Host/Process Utility/Target and explicitly avoids the `gdb-remote` process plugin because of a deep cycle; the main study note is this separation between remote platform support and remote process protocol support.
