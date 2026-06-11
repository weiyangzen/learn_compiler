# Research: sources/llvm-project/llvm/utils/gn/secondary/libcxx/src/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/libcxx/src/BUILD.gn`
Builds libc++ shared/static/experimental libraries with many feature args controlling new/delete, exceptions, RTTI, filesystem, compiler-rt builtins, and linker-script behavior. Key integration points are deps on compiler-rt builtins, `//libc:common_utils`, generated libc++ headers, libc++abi, and libunwind; major risks are the many ABI-affecting knobs, platform-specific visibility/link behavior, and the deliberate use of linker scripts/symlinks to shape installed shared-library behavior.
