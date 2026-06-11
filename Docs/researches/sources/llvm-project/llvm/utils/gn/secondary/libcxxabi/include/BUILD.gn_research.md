# Research: sources/llvm-project/llvm/utils/gn/secondary/libcxxabi/include/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/libcxxabi/include/BUILD.gn`
Copies `__cxxabi_config.h` and `cxxabi.h` into the shared generated libc++ include directory. Its role is public ABI header staging for consumers like libc++; the risk is mostly consistency with the runtime actually built.
