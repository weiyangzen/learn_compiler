# Research: sources/llvm-project/llvm/utils/gn/secondary/libcxxabi/src/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/libcxxabi/src/BUILD.gn`
Builds libc++abi shared/static libraries from C++ ABI/STL support sources, with args for exceptions, new/delete definitions, and hermetic static visibility. Integration points are deps on compiler-rt builtins, libc++ headers, and libunwind, while key config comes from `cxxabi_config`; study should note the source split between exception/noexception mode and Linux/Fuchsia thread-atexit support, and the risk is ABI mismatch if its knobs diverge from libc++.
