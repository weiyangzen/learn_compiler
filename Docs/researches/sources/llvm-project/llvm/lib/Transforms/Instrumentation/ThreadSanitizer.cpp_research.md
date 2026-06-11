# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/ThreadSanitizer.cpp

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/ThreadSanitizer.cpp`
- Purpose: function/module ThreadSanitizer instrumentation pass; inserts runtime calls for memory accesses, atomics, memintrinsics, and function entry/exit.
- Important symbols/config: hidden CLI flags gate memory/atomic/memintrinsic/volatile/read-before-write behavior; `ThreadSanitizer::initialize` declares the `__tsan_*` ABI surface for sized, unaligned, volatile, compound, and atomic operations.
- Dependencies/integration: uses `TargetLibraryInfo` for attributes and libc classification, `EscapeEnumerator` for exit/unwind coverage, capture tracking to omit non-captured allocas, and module ctor insertion for `__tsan_init`.
- Risks/study notes: pass rewrites atomics and memintrinsics destructively (`eraseFromParent` after replacement), only supports access sizes 1/2/4/8/16 bytes, skips non-zero address spaces and `swifterror`, and treats some atomic visibility cases conservatively to preserve race semantics.
