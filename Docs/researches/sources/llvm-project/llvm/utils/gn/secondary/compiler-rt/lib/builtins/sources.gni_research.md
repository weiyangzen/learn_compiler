# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/builtins/sources.gni

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/builtins/sources.gni`
Defines `compiler_rt_exclude_atomic_builtin`, computes `builtins_defines`, and assembles the large platform/CPU-conditional `builtins_sources` list. This file is the real source-selection policy for compiler-rt builtins across x86/ARM/AArch64/RISC-V/Hexagon/PPC/etc. Study it as the authoritative mapping from target properties to builtin implementation files; risk is high parity complexity.
