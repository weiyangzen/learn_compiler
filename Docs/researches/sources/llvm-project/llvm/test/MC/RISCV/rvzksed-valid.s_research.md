# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzksed-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzksed-valid.s`
Purpose: positive coverage for `+zksed` SM4 instructions. Important symbols/config: `sm4ed` and `sm4ks` with immediate lane index `3`; objdump uses `--no-print-imm-hex`. Dependencies/integration: small regression for scalar crypto op encoding; risk/study note: immediate-range negatives are not tested here.
