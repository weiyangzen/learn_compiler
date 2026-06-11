# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets_with_mcas.gni

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets_with_mcas.gni`
Purpose: computes which selected targets provide target-specific MCA extensions. Key symbol: `targets_with_mcas` for `AMDGPU`, `RISCV`, `X86`. Integration: used by `AllTargetsMCAs` and `llvm-mca`. Risks/study: small whitelist means other targets still use generic MCA if possible, or none.
