# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/extended-register.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/extended-register.s`
Purpose: validates extended-register integer ALU forms (`sxtb/sxth/uxtw/uxtx/...`) on Exynos. Important instructions mix 32-bit and 64-bit destinations with signed/unsigned extension and shift amounts; M5 slightly improves throughput for some plain forms. Dependencies/integration: relies on operand-extension folding in the instruction model. Risks/study notes: useful counterpart to shifted-register tests; it shows which extension modes remain single-uop and whether extension increases latency.
