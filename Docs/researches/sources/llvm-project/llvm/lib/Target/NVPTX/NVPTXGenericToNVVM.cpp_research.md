# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXGenericToNVVM.cpp

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXGenericToNVVM.cpp`
- Purpose: rewrites generic-address-space globals into explicit NVVM/NVPTX global-address-space globals and repairs their uses.
- Important symbols/configuration: `GenericToNVVM::runOnModule`, `GVMap`, `ConstantToValueMap`, `remapConstant`, `remapConstantVectorOrConstantAggregate`, `remapConstantExpr`, legacy/new PM pass wrappers.
- Dependencies: NVPTX base info and opaque-type helpers, LLVM IRBuilder, constant/value mapping, constant folding.
- Integration role: canonicalization pass before backend lowering so module-scope globals do not remain in generic address space.
- Risks: only clones globals in generic address space that are non-opaque and not `llvm.*`; constant-expression support is selective and `llvm_unreachable` on unsupported forms. Function bodies may gain new instructions in entry blocks due to constant rematerialization.
- Study notes: instruction operands using remapped globals become `addrspacecast` back to generic for IR correctness, while remaining initializer uses are rewritten with plain pointer casts because initializers cannot use `cvta`.
