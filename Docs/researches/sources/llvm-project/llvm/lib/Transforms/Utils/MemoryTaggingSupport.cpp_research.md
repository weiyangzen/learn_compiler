# Research: sources/llvm-project/llvm/lib/Transforms/Utils/MemoryTaggingSupport.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/MemoryTaggingSupport.cpp`
Purpose: shared support for stack memory-tagging implementations such as HWASan and AArch64 stack tagging, covering lifetime analysis, interesting-alloca discovery, debug annotation, and platform-specific helpers.

Important symbols/configuration:
- Lifetime/reachability helpers:
  - `forAllReachableExits` finds return/lifetime_end sites where untagging must happen.
  - `isSupportedLifetime` rejects problematic lifetime-start/end interleavings.
  - `getUntagLocationIfFunctionExit` identifies exit instructions, including musttail returns.
- `StackInfoBuilder::visit` collects interesting allocas, lifetime intrinsics, debug variable records, returns, and `canReturnTwice` calls into `Info`.
- `StackInfoBuilder::getAllocaInterestingness` filters to static, sized, non-zero, non-promotable, non-`inalloca`, non-`swifterror` allocas, optionally excluding stack-safe ones via `StackSafetyInfo`.
- `alignAndPadAlloca` rewrites allocas to larger aligned/padded structs while preserving metadata and flags.
- Platform/register helpers: `readRegister`, `getPC`, `getFP`, `getDarwinSlotPtr`, `getAndroidSlotPtr`.
- Debug/tag helpers: `annotateDebugRecords` prepends DWARF tag-offset ops; `incrementThreadLong` advances a thread-local ring-buffer pointer with architecture-specific wrap rules.

Dependencies:
- CFG reachability, post-dominators, loop info, stack safety analysis, debug-info records, intrinsic builders, and target triple handling.

Integration role:
- Provides the non-policy substrate used by concrete memory-tagging passes to locate allocas, compute instrumentation points, and update debug/TLS state correctly.

Risks:
- Lifetime correctness is subtle; helper predicates deliberately reject unsupported patterns instead of risking mis-tagging.
- `alignAndPadAlloca` replaces the alloca type with a struct, so any consumer assumptions about the original allocated type must be mediated through the rewritten uses.
- Platform helpers encode ABI-specific details, especially Darwin/Android TLS slot access and ring-buffer wrap encoding.

Study notes:
- The most useful entry points are `StackInfoBuilder::visit` and `getAllocaInterestingness`; they define the selection model for instrumentation.
- `incrementThreadLong` is worth reading with its comment; it encodes nontrivial pointer-wrap arithmetic tied to runtime layout.
