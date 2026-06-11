# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/tools/lldb-dap/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/tools/lldb-dap/BUILD.gn`
Builds the `lldbDAP` static library implementing Debug Adapter Protocol support. It depends on `liblldb`, Host, LLVM Option/Support, and on Windows links `ws2_32`; the large source list shows a handler-per-request organization, so this is the main DAP server logic.
