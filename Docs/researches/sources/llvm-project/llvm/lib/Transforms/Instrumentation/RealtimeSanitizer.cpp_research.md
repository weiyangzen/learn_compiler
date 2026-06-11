# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/RealtimeSanitizer.cpp

Source group: `group-006668-2b85f6f703df`
Grouped report: `Docs/researches/groups/group-006668-2b85f6f703df_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/RealtimeSanitizer.cpp`
- Purpose: very small module pass for RealtimeSanitizer. It adds runtime entry/exit hooks for functions marked `SanitizeRealtime`, and emits a blocking-call notification for functions marked `SanitizeRealtimeBlocking`.
- Important symbols: ctor/init names `rtsan.module_ctor` and `__rtsan_ensure_initialized`, helpers `insertCallBeforeInstruction`, `insertCallAtFunctionEntryPoint`, `insertCallAtAllFunctionExitPoints`, and the two per-function runners.
- Dependencies/integration: uses `getOrCreateSanitizerCtorAndInitFunctions` plus `appendToGlobalCtors` to ensure runtime init. Instrumentation is simple IRBuilder call insertion at function entry and every `ret`.
- Behavior details: blocking-mode creates a global string from the demangled function name and passes it to `__rtsan_notify_blocking_call`. Realtime enter/exit use zero-arg hooks.
- Risks/study notes: no special CFG handling beyond return scanning, so non-returning/unwind-only paths are not covered here. This file is straightforward runtime hook insertion, unlike the more stateful sanitizers nearby.
