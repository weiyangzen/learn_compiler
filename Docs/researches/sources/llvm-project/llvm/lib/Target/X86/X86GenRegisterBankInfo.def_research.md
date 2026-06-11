# Research: sources/llvm-project/llvm/lib/Target/X86/X86GenRegisterBankInfo.def

Source group: `group-006617-60e0f8310c19`
Grouped report: `Docs/researches/groups/group-006617-60e0f8310c19_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86GenRegisterBankInfo.def`

Defines static register-bank partial mappings and value mappings for X86 GlobalISel register bank selection. It is manually maintained despite the name suggesting generated content.

Important symbols/configuration:
- `PartMappings[]` maps bit-width slices to banks: GPR (`8/16/32/64`), vector/FP register bank `VECR` (`32/64/128/256/512`), and x87-style `PSR` (`32/64/80`).
- `PartialMappingIdx` and `ValueMappingIdx` provide stable indices for clients.
- `ValMappings[]` uses `INSTR_3OP` and `BREAKDOWN` macros to create repeated 3-operand mappings, one mapping per operand, for common binary/ternary instruction forms.
- `getValueMapping` currently only supports up to 3 operands and contiguous indices from `PMI_GPR8` through `PMI_PSR80`; everything else hits `llvm_unreachable`.

Dependencies and integration role:
- Consumed by `X86RegisterBankInfo` implementation via `GET_TARGET_REGBANK_INFO_*` include patterns.
- Encodes how LLT-like value sizes are associated with X86 register banks during GlobalISel bank selection.

Risks:
- The file is hand-written and index-sensitive. The comments around `ValMappings` indices look inconsistent for the PSR entries, so changes require careful recounting.
- `getValueMapping` is intentionally narrow; new multi-operand patterns or mixed-bank instructions will need more than this table.
- Macro/include-guard style means errors surface at include sites, not here.

Study notes:
- Treat `PartialMappingIdx` ordering as ABI-like within this file; `ValueMappingIdx` depends on `Idx * 3`.
- The three-bank model here is coarse: GPR, vector/SSE/AVX, and x87 pseudo-stack registers.
