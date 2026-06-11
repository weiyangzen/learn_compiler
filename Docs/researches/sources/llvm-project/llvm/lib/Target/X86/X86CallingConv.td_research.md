# Research: sources/llvm-project/llvm/lib/Target/X86/X86CallingConv.td

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86CallingConv.td`
- TableGen specification for most X86 ABI behavior: root argument/return conventions, subtarget-conditional delegation, regcall/vectorcall/Swift/HiPE/GHC/Intel OpenCL/interrupt/MCU variants, and the callee-saved register sets tied to those ABIs.
- Important structure starts with predicate helpers (`CCIfSubtarget`, `CCIfRegCallv4`, `CCIfIsVarArgOnWin`), register-class bundles for regcall, then a large set of `CallingConv` defs culminating in root `CC_X86`/`RetCC_X86`; it also encodes stack-slot sizes/alignment, shadow-register behavior, indirect passing on Win64, and special promotion rules for mask/vector booleans and i128/fp128.
- Risks and study notes: ordering is semantically critical because earlier rules shadow later ones; comments document ABI quirks such as non-AH multi-i8 returns, Win64 vector indirection, and byval-before-register assignment for `PreserveNone`; generated code is included from `X86GenCallingConv.inc`.
