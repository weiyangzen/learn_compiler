# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-forwarding.s

Source group: `group-007022-81655283fc2e`
Grouped report: `Docs/researches/groups/group-007022-81655283fc2e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-forwarding.s`
- Purpose: timeline-based forwarding test for specific dependency chains on C1 Nano, using multiple `LLVM-MCA-BEGIN/END` regions instead of instruction-table dumps.
- Configuration: runs `llvm-mca ... --instruction-info=0 --resource-pressure=0 --timeline --timeline-max-iterations=2 < %s`; this file itself is the benchmark input.
- Important symbols: code regions `adrp`, `simd_mac_mla`, `simd_mac_dot`, `simd_mac_long`, `simd_mac_mixed`, `simd_mac_mul_to_accum`, and `simd_mac_size_mismatch`; checked fields are total cycles, block throughput, and per-instruction timeline states.
- Dependencies/integration: exercises forwarding assumptions between address-generation and load (`adrp` -> `ldr`), within same-family SIMD accumulators, across mixed accumulator families, and across accumulator-size mismatches.
- Risks: timeline tests are brittle because even small scheduler or forwarding-model changes alter spacing/columns; this file verifies model behavior, not correctness of any algorithmic output.
- Study notes: same-family accumulator chains pipeline cleanly; mixed MAC families also overlap well; `mul -> mla` and especially element-width mismatches serialize much more aggressively (`805` cycles for the size-mismatch region), which is the main behavioral signal.
