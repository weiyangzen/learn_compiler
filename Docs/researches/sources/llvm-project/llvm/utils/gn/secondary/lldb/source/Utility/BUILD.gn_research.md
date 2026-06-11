# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Utility/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Utility/BUILD.gn`
Builds low-level LLDB utilities: args, streams, file specs, events, status, GDB remote packet helpers, UUIDs, ZIP handling, and more. It depends only on LLVM BinaryFormat/Support/TargetParser, making it the cleanest low-level base in the LLDB stack; on Windows it also links RPC/socket libs.
