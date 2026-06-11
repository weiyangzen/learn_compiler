# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_gdb_jit_nonzero_alignment_offsets.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_gdb_jit_nonzero_alignment_offsets.s`
Purpose: regression test that debugger-support logic tolerates text blocks with nonzero alignment offsets after weak definition coalescing. This file weak-defines `ExtraDef`, then defines `_main`; the external strong `ExtraDef` override should leave `_main` as the only text block with alignment offset 4. Integration role: GDB JIT registration robustness with unusual block layout. Risk: success-only, but targets a subtle crash class.
