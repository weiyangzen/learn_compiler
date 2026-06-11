# Research: sources/llvm-project/llvm/unittests/IR/IntrinsicsTest.cpp

Source group: `group-007248-0ce7d16479ed`
Grouped report: `Docs/researches/groups/group-007248-0ce7d16479ed_research.md`

## `sources/llvm-project/llvm/unittests/IR/IntrinsicsTest.cpp`
- Purpose: validates intrinsic name lookup, target-builtin mapping, declaration synthesis for overloaded/non-overloaded/vararg intrinsics, and `IRBuilder::CreateIntrinsic` behavior.
- Important symbols/configuration: `IntrinsicsTest` fixture builds a minimal module/basic block; `makeIntrinsic()` materializes a call from `Intrinsic::getOrInsertDeclaration`; tests cover `lookupIntrinsicID`, `getIntrinsicForClangBuiltin`, `getIntrinsicForMSBuiltin`, `getFnAttributes`, and intrinsic class hierarchy under `IntrinsicInst.h`.
- Dependencies: core intrinsic headers plus many target-specific intrinsic header sets (`AArch64`, `AMDGPU`, `ARM`, `BPF`, `DirectX`, `Hexagon`, `LoongArch`, `Mips`, `NVPTX`, `PowerPC`, `RISCV`, `S390`, `X86`), reflecting that builtin lookup is target-sensitive.
- Integration role: protects the string-to-ID tables, overload mangling rules in intrinsic declarations (`llvm.umax.i32`, `llvm.prefetch.p1`, statepoint suffixing), and the typed builder path used by frontends and optimization passes.
- Risks: builtin lookup expectations are hardcoded to current intrinsic registries and target prefixes, so renames/tablegen changes will break these tests; the ASAN-oriented non-null-terminated `StringRef` test is specifically guarding against out-of-bounds lookup logic; coverage focuses on declaration/build-time typing, not intrinsic runtime semantics.
- Study notes: useful reference for how LLVM resolves overloaded intrinsic names from return/argument types, how vararg intrinsics like `experimental_gc_statepoint` are declared, and how instrumentation-profile intrinsics inherit through the `InstrProf*` class hierarchy.
