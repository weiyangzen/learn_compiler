# Research: sources/llvm-project/llvm/unittests/IR/ConstantsTest.cpp

Source group: `group-007246-858b027e7a58`
Grouped report: `Docs/researches/groups/group-007246-858b027e7a58_research.md`

## `sources/llvm-project/llvm/unittests/IR/ConstantsTest.cpp`
- Purpose: broad unit coverage for LLVM IR constants, constant expressions, constant folding, C API helpers, RAUW through constants, poison/undef behavior, vector splats, and some `DataLayout`-sensitive folding.
- Important symbols: `ConstantExpr::*` builders, `ConstantFoldBinaryInstruction`, `ConstantArray`/`ConstantVector` canonicalization to `ConstantData*`, `replaceAllUsesWith()` propagation through aggregates and GEPs, `LLVMAddAlias2`, `LLVMBlockAddress`, `LLVMConstFPFromBits`, and `toConstantRange()` on a byte-vector-like constant.
- Dependencies: core IR constant classes, `llvm-c/Core.h`, `AsmParser`, `Module`, `LLVMContext`, `Instruction`, `ConstantRange`, `DataLayout`-affected folding, and `gtest`.
- Integration role: verifies user-visible constant behavior across both C++ and C APIs, including folding of `i1` arithmetic, pointer/int cast folding, exact instruction reification from `ConstantExpr`, alias/block-address bindings, and poison-vs-undef distinctions in aggregates.
- Risks: several tests lock in current legacy/conservative behavior, such as function-pointer alignment assumptions when `DataLayout` is underspecified; the `CHECK` macro asserts exact printed instruction strings, so IR printer changes can break tests without semantic regressions.
- Study notes: this file is the best map for “what LLVM treats as a canonical constant form” and how constant objects self-rewrite after RAUW. The poison/undef vector tests are also a useful reference for elementwise equality semantics.
