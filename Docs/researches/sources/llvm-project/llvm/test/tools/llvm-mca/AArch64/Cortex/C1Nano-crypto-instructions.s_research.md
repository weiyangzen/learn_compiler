# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-crypto-instructions.s

Source group: `group-007022-81655283fc2e`
Grouped report: `Docs/researches/groups/group-007022-81655283fc2e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-crypto-instructions.s`
- Purpose: auto-generated `llvm-mca` regression for C1 Nano’s AArch64 crypto scheduling model, checking instruction-table metadata and per-resource pressure for AES, SHA1/256/512, SHA3, SM3, and SM4 operations.
- Configuration: runs `llvm-mca -mtriple=aarch64 -mcpu=c1-nano -mattr=+sve-aes,+sha3,+sm4 -instruction-tables` on `../Inputs/crypto-instructions.s`, so feature gating is part of the contract.
- Important symbols: `C1NanoUnitVALU0/1` handle the lighter crypto/vector ops; `C1NanoUnitVMC` is the dominant unit for `sha512*`, `sm3*`, and `sm4*`. Latencies split into a fast tier (`3-4`) and a heavy tier (`9`), with heavy ops at `RThroughput 7.00`.
- Integration role: validates that the C1 Nano itinerary/scheduler tables in LLVM map crypto opcodes onto the expected functional units and expose no load/store/side-effect flags.
- Risks: assertions are fully generated and very specific, so any scheduler retune, resource rename, or instruction-definition change will cause broad churn; dependence on the unseen input file means only the checked output is authoritative here.
- Study notes: the standout behavior is the bottleneck on `VMC` (`91.00` pressure/iteration), while AES/SHA1/SHA256-class ops are modeled as balanced across `VALU0/1`.
