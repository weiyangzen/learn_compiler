# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsCCState.cpp

Source group: `group-006533-91ba00865889`
Grouped report: `Docs/researches/groups/group-006533-91ba00865889_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsCCState.cpp`
- Purpose: tiny MIPS-specific extension point for calling-convention state, currently only detecting a special MIPS16 hard-float helper convention at call sites.
- Important symbols:
  - `MipsCCState::getSpecialCallingConvForCallee()`: if the subtarget is `inMips16HardFloat()`, inspects a `GlobalAddressSDNode`, looks up the corresponding `Function`, and checks for the `__Mips16RetHelper` function attribute.
  - Returns `Mips16RetHelperConv` or `NoSpecialCallingConv`.
- Dependencies:
  - `MipsSubtarget` for mode check.
  - SelectionDAG node kinds (`GlobalAddressSDNode`) and IR `Module`/`Function` lookup.
- Integration role: bridges IR-level function attributes into CC lowering decisions consumed by TableGen-generated calling-convention code.
- Risks:
  - Works only when the callee is directly visible as a `GlobalAddressSDNode`; indirect calls or other SDNode forms bypass this path.
  - Symbol-to-function lookup is name-based and local to the parent module.
- Study notes:
  - This file only makes sense together with `MipsCCState.h` and `MipsCallingConv.td`, where `SpecialCallingConv` is actually consumed.
