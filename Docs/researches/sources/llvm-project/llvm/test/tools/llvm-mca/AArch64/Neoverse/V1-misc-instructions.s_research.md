# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-misc-instructions.s

Source group: `group-007043-9508e652ab0d`
Grouped report: `Docs/researches/groups/group-007043-9508e652ab0d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-misc-instructions.s`
- Purpose: fallback coverage for miscellaneous/system instructions that the comment says lack explicit scheduling information in the Neoverse V1 SOG.
- Key configuration: self-contained `-instruction-tables` run over the file body.
- Important symbols/data: includes barrier/system/trap-style instructions such as `at`, `clrex`, `csdb`, `dmb`, `isb`, `pssbb`, `svc`, `smc`, `hvc`, `sysl`.
- Observed model: every instruction is treated as `1` uOp, latency `1`, reciprocal throughput `0.13`; many are flagged `HasSideEffects (U)`, and some are also marked both `MayLoad` and `MayStore`.
- Dependencies/integration: this acts as a sanity check for default or conservative modeling of privileged/synchronization instructions in `llvm-mca`’s AArch64 backend.
- Risks/study notes: because these are “basic instructions without scheduling information,” the test mainly locks in conservative defaults; resource pressure is entirely blank, so it will not catch backend changes beyond flags/latency/throughput defaults.
