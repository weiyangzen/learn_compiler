# Research: sources/llvm-project/llvm/unittests/Analysis/TargetLibraryInfoTest.cpp

Source group: `group-007229-10582b58f39a`
Grouped report: `Docs/researches/groups/group-007229-10582b58f39a_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/TargetLibraryInfoTest.cpp`
- Purpose: exhaustive prototype-recognition tests for `TargetLibraryInfo`, verifying both rejection of invalid declarations and successful mapping of large numbers of known library routines to `LibFunc` identifiers.
- Important symbols:
  - `TargetLibraryInfoTest` fixture owns `LLVMContext`, `TargetLibraryInfoImpl`, `TargetLibraryInfo`, parsed `Module`, and helpers `parseAssembly()` / `isLibFunc()`.
  - `InvalidProto` iterates across the full `LibFunc` enum with an obviously wrong function type to ensure false negatives, plus a targeted bad `labs` prototype.
  - `SizeReturningNewInvalidProto` stress-tests newer allocation-family recognizers with invalid parameter/return shapes.
  - `ValidProto` is the main compatibility matrix: hundreds of declarations across libc/libm/C++ allocation/operator new/delete families, checked after forcing each `LibFunc` available.
  - `TLITestAarch64` covers opcode/type-to-libfunc lowering, here `Instruction::FRem` to `fmod`/`fmodf` on AArch64.
- Dependencies/configuration: heavily depends on textual IR parsing, correct data layout (`p:64:64:64` for `size_t`-sensitive declarations), target triple defaults, and `TargetLibraryInfo`’s per-target naming rules.
- Integration role: acts as a large ABI/prototype conformance suite for optimizer logic that reasons about known libc/libm functions and C++ allocation entry points.
- Risks:
  - The `ValidProto` list is effectively a hard-coded compatibility inventory; any change to libfunc naming, supported signatures, opaque pointer expectations, or target-specific aliases can cause wide test fallout.
  - Because availability is forcibly enabled, failures isolate recognizer logic rather than target defaults; that is useful diagnostically but means target-availability regressions are not covered here.
  - ABI-sensitive functions like size-returning new/new[] and MSVC-mangled operators are easy to break during signature-table updates.
- Study notes: the most informative pieces are `isLibFunc()` and the contrast between `InvalidProto`/`ValidProto`; they show that TLI matching is prototype-driven, not just name-driven.
