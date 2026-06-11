# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/tools/lldb-server/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/tools/lldb-server/BUILD.gn`
Builds `lldb-server`, generating option defs for LLGS and platform modes and selecting process/platform/object plugins by OS. It depends on Host, Initialization, ARM instruction emulation, Version, LLVM Option/Support, and various plugins; the Android special `output_dir` under `runtimes_ndk_cxx` is notable, and the main risk is the large OS-conditional plugin matrix plus several TODOs around signing and missing platforms.
