# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCCallingConv.cpp

Source group: `group-006546-975df2f114e5`
Grouped report: `Docs/researches/groups/group-006546-975df2f114e5_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCCallingConv.cpp`
- Purpose: custom C++ helpers used by the PowerPC calling-convention TableGen descriptions, then pulls in generated lowering code via `#include "PPCGenCallingConv.inc"`.
- Important symbols/configuration: `CC_PPC_AnyReg_Error` rejects `AnyReg` except for stackmap/patchpoint. `CC_PPC64_ELF_Shadow_GPR_Regs` implements ELFv2 GPR shadowing for FP/vector/`f128` args. The PPC32 SVR4 helpers enforce odd/even register alignment, prevent partially-register-passed `ppcf128`, and split SPE `f64` values across paired GPRs for args/returns.
- Dependencies: `CCState`, `CCValAssign`, `MVT`, `PPCSubtarget`, and the generated calling-convention matcher code.
- Integration role: these helpers are referenced by name from `PPCCallingConv.td`; they do the parts that are awkward or impossible to express declaratively in TableGen.
- Risks: several helpers intentionally mutate allocation state but return `false` so matching continues; that is correct here but easy to misread. Register parity logic is also subtle because “odd/even” ABI wording does not map directly to array indices.
- Study notes: this file makes most sense when read side-by-side with the `.td` file, especially for the custom hooks.
