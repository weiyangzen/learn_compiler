# Research: sources/llvm-project/llvm/lib/Target/X86/X86CleanupLocalDynamicTLS.cpp

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86CleanupLocalDynamicTLS.cpp`
- Machine pass for ELF local-dynamic TLS that reuses one computed module TLS base along a dominator subtree, replacing repeated `TLS_base_addr32/64` calls with copies.
- Core flow is `shouldSkipLocalDynamicTLS` using `X86MachineFunctionInfo::getNumLocalDynamicTLSAccesses`, then `cleanupLocalDynamicTLS`/`VisitNode`; first TLS-base call on a dominator path gets a new virtual register via `SetRegister`, later calls are rewritten by `ReplaceTLSBaseAddrCall`.
- Study notes and risks: the optimization is purely dominator-based and CFG-preserving, so it is path-sensitive only to dominance, not to value equivalence beyond that; it skips entirely unless there are at least two recorded local-dynamic accesses.
