# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvknhb.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvknhb.s`
Purpose: checks P470 scheduling for `Zvknhb` SHA-2 vector instructions `vsha2ms/ch/cl`, over `e32` and `e64`.

Important symbols/config: comment limits legal SEW to `e32` or `e64`. Assertions show 3-cycle latency, LMUL-scaled throughput, and identical `e32`/`e64` behavior for the same LMUL. Resource pressure is again concentrated on `SiFiveP400VEXQ0`.

Dependencies/integration: exercises SHA-2 vector crypto instruction support and scheduler modeling on P400. It complements the AES and SM3/SM4 suites.

Risks/study notes: because all three instructions map to the same numbers here, hidden instruction-specific differences would not be caught. The main takeaway is the model’s SEW insensitivity within the legal set.
