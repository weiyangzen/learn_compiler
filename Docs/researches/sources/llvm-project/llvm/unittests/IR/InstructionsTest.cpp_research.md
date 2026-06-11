# Research: sources/llvm-project/llvm/unittests/IR/InstructionsTest.cpp

Source group: `group-007248-0ce7d16479ed`
Grouped report: `Docs/researches/groups/group-007248-0ce7d16479ed_research.md`

## `sources/llvm-project/llvm/unittests/IR/InstructionsTest.cpp`
- Purpose: broad regression coverage for LLVM IR instruction APIs, spanning construction, operand iteration, attribute/debug metadata behavior, cast legality, vector/scalable-vector edge cases, C API wrappers, and helper predicates on instructions.
- Important symbols/configuration: `parseIR()` for inline IR assembly; `ModuleWithFunctionTest` fixture; heavy use of `IRBuilder`, `DataLayout`, `MDBuilder`, `NoFolder`, `Intrinsic`, `CallInst`/`InvokeInst`/`SwitchInst`/`ShuffleVectorInst`/`AllocaInst`; explicit `DataLayout` strings exercise pointer/address-size-sensitive behavior.
- Dependencies: `llvm/IR/*`, `llvm/Analysis/ValueTracking.h`, `llvm/Analysis/VectorUtils.h`, `llvm-c/Core.h`, asm parser support, and `gtest`/`gmock`. The file tests both C++ IR classes and the stable C API surface (`LLVMGetCastOpcode`, switch APIs, atomic builder APIs).
- Integration role: acts as a catch-all contract test for instruction semantics that other IR transforms, analyses, frontends, and the C bindings rely on. Especially notable are tests around cast legality, debug-location dropping, poison-generating flags, constrained FP mapping, shuffle-mask classification, and alloca size computation.
- Risks: many tests depend on synthetic `DataLayout` strings and hand-built IR, so failures often indicate subtle ABI/layout regressions; some coverage is crash-oriented rather than semantic (`GetPointerBaseWithConstantOffset`, scalable shuffle cases); manual allocation/deletion means the tests also implicitly exercise ownership conventions; deprecated `BranchInst` APIs are still covered under suppression macros.
- Study notes: this file is a useful map of “edge semantics” in LLVM IR: vector-of-pointer GEPs, `AddrSpaceCast` vs `BitCast`, metadata-preserving call/invoke cloning, `skipDebugIntrinsics`, `dropPoisonGeneratingFlags`, profile-weight saturation, `FPMathOperator` classification, and newer instruction forms like `freeze` and `callbr`.
