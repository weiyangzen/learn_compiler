# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SanitizerStats.cpp

Source group: `group-006695-f855aeac6683`
Grouped report: `Docs/researches/groups/group-006695-f855aeac6683_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SanitizerStats.cpp`

- Purpose: emit IR support data and registration code for sanitizer runtime statistics collection.
- Main class flow:
  - `SanitizerStatReport::SanitizerStatReport(Module *)` prepares a placeholder module-global stats object.
  - `create(IRBuilder<>&, SanitizerStatKind)` appends one stat descriptor and emits a call to `__sanitizer_stat_report` with the address of that descriptor.
  - `finish()` materializes the final global stats structure and registers it via a generated global constructor calling `__sanitizer_stat_init`.
- Important data layout:
  - Per-stat descriptor type is `[2 x ptr]`; the first slot is null, the second stores the stat kind encoded into pointer bits via `inttoptr`.
  - Module stats struct layout is `{ ptr, i32, [N x stat] }`.
  - The initial `ModuleStatsGV` is created with an empty-array type, then replaced later because LLVM globals cannot change type in place.
- Dependencies:
  - IR building and constant construction from `IRBuilder`, `Constants`, `GlobalVariable`.
  - Constructor registration through `appendToGlobalCtors`.
  - External runtime hooks: `__sanitizer_stat_report` and `__sanitizer_stat_init`.
- Integration role:
  - Instrumentation sites call `create(...)` while generating checks; module finalization must call `finish()` once to publish accumulated metadata to the sanitizer runtime.
- Risks / invariants:
  - If no stats were collected, `finish()` deletes the placeholder global and emits nothing.
  - Encoding `SanitizerStatKind` into a pointer assumes the runtime interprets that tagged pointer contract correctly.
  - The GEP used in `create(...)` is based on the placeholder empty-struct type; later `replaceAllUsesWith` migrates users to the real populated global.
- Study notes:
  - This file is mostly IR metadata/plumbing, not counting logic.
  - The two-phase global creation pattern is the key implementation trick.
