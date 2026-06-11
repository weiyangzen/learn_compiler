# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/Process/Windows/Common/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/Plugins/Process/Windows/Common/BUILD.gn`
Builds Windows native process/common support with extensive Win32 register-context and debugger-thread code, and links `psapi`, `rpcrt4`, and `ws2_32`. It depends on the Windows dynamic-loader plugin plus Core/Host/Interpreter/Symbol/Target, making it the Windows analog to Linux native process support.
