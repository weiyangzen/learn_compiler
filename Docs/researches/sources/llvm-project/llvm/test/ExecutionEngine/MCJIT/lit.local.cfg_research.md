# Research: sources/llvm-project/llvm/test/ExecutionEngine/MCJIT/lit.local.cfg

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/MCJIT/lit.local.cfg`
Purpose: broad MCJIT test gating based on built targets, host architecture, target triple quirks, and `native` availability. It rejects unsupported host arches, 32-bit Darwin i386, non-ppc64 PowerPC, and cross-compilation setups. Integration role: ensures MCJIT tests only run in environments where execution is expected to work. Risk: arch-name normalization mismatch is noted in comments.
