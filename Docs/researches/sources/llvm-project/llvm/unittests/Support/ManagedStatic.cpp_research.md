# Research: sources/llvm-project/llvm/unittests/Support/ManagedStatic.cpp

Source group: `group-007259-7177b81ed032`
Grouped report: `Docs/researches/groups/group-007259-7177b81ed032_research.md`

## `sources/llvm-project/llvm/unittests/Support/ManagedStatic.cpp`
- Purpose: checks `ManagedStatic` lazy initialization under concurrency, nested statics behavior, and custom create/delete hooks.
- Important symbols/configuration: `ManagedStatic<T>`, `isConstructed()`, custom creator/deletor template params, thread gate `LLVM_ENABLE_THREADS`, `HAVE_PTHREAD_H`, `!__has_feature(memory_sanitizer)`.
- Dependencies: `llvm/Support/ManagedStatic.h`, allocator helpers like `safe_malloc`, pthreads when available.
- Integration role: validates lazy singleton-style infrastructure that many LLVM subsystems depend on during startup/shutdown.
- Risks: thread test is heavily platform/config gated; no explicit teardown-order test beyond nested destructor touching `Ms1`; custom delete path only checks value visibility, not shutdown invocation.
- Study notes: the nested test shows constructing `Ms2` constructs `Ms1`, and `Nest::~Nest()` assumes `Ms1` still exists during managed-static destruction.
