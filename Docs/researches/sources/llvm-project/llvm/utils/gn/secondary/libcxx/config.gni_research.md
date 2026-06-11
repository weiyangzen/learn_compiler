# Research: sources/llvm-project/llvm/utils/gn/secondary/libcxx/config.gni

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/libcxx/config.gni`
Declares libc++ build arguments for ABI version/namespace and whether to build the timezone database, defaulting TZDB to Linux only. These args feed header generation and source packaging; risk is that ABI knobs are globally influential and must match the rest of the C++ runtime stack.
