# Research: sources/llvm-project/llvm/utils/gn/secondary/libunwind/src/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/libunwind/src/BUILD.gn`
Builds libunwind shared/static outputs, selecting Android-specific output subdirectories under compiler-rt resource paths and otherwise using `runtimes_dir`. Important knobs are `_LIBUNWIND_IS_NATIVE_ONLY`, macOS and Android conditionals, hidden-vs-exported static variants, and deps on compiler-rt builtins; risks are strong platform divergence and output-path coupling to compiler-rt conventions.
