# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemProfInstrumentation.cpp

Source group: `group-006667-8ca81f05f9f3`
Grouped report: `Docs/researches/groups/group-006667-8ca81f05f9f3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemProfInstrumentation.cpp`

Purpose: instruments memory accesses and memory intrinsics for MemProf, either by inline shadow-memory counter increments or runtime callbacks, and injects module/runtime setup globals and constructors.

Important symbols/configuration:
- Versioning/runtime names:
  - `LLVM_MEM_PROFILER_VERSION`
  - `__memprof_init`
  - `__memprof_shadow_memory_dynamic_address`
  - `__memprof_profile_filename`
  - `__memprof_histogram`
- Shadow mapping constants:
  - `DefaultMemGranularity = 64`
  - `HistogramGranularity = 8`
  - `DefaultShadowScale = 3`
- Major CLI flags:
  - read/write/atomic instrumentation toggles
  - callback mode via `memprof-use-callbacks`
  - callback prefix override
  - mapping scale/granularity
  - stack instrumentation toggle
  - histogram mode
  - runtime default options
- Stats track instrumented vs skipped stack accesses.

Dependencies and mechanics:
- `ShadowMapping` encodes `shadow = ((mem & mask) >> scale) + DynamicShadowOffset`.
- `MemProfiler::isInterestingMemoryAccess` recognizes:
  - loads/stores
  - `atomicrmw` / `cmpxchg`
  - masked load/store intrinsics
  - excludes non-AS0 pointers, `swifterror`, MemProf’s own shadow load, PGO counter sections, and LLVM/internal profiler globals.
- `instrumentAddress` either calls runtime hooks or emits inline load/add/store on shadow memory; histogram mode saturates at 255 using a split conditional block.
- `instrumentMaskedLoadOrStore` instruments vector lanes individually, respecting constant or dynamic masks.
- `instrumentMemIntrinsic` rewrites `memmove`/`memcpy`/`memset` to MemProf runtime functions.
- Module pass always creates ctor/init plumbing and global config variables via `createSanitizerCtorAndInitFunctions`, `appendToGlobalCtors`, and COMDAT-aware globals.

Integration role:
- Function pass injects per-access profiling.
- Module pass injects runtime initialization and IR-visible globals consumed by the MemProf runtime.
- Special-cases Objective-C `+load` methods to force early `__memprof_init` before static constructors.

Risks:
- Inline shadow logic assumes dynamic shadow address is initialized and address-space 0 mapping is valid.
- Histogram mode is restricted by an assertion to default mapping granularity.
- Stack accesses are skipped by default, which affects coverage.
- `ClDebugFunc == F.getName()` causes early return, so the named function is not instrumented; this is easy to misread as “only debug this function”.
- Masked vector instrumentation can increase CFG size substantially due to per-lane conditional blocks.

Study notes:
- This file cleanly separates module setup from per-function instrumentation.
- The exclusion logic in `isInterestingMemoryAccess` is the key correctness filter.
- `initializeCallbacks` centralizes all runtime symbol declarations, making callback ABI easy to audit.
