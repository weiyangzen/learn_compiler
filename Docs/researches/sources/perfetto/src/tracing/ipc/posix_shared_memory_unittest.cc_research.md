# Research: sources/perfetto/src/tracing/ipc/posix_shared_memory_unittest.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/posix_shared_memory_unittest.cc`
- Purpose: unit tests for POSIX shared-memory lifetime, mapping, FD ownership, and seal policy.
- Important tests:
  - `DestructorUnmapsMemory`: verifies `munmap` on destruction.
  - `DestructorClosesFD`: verifies FD ownership/closure.
  - `AttachToFdWithoutSeals`: allows unsealed temp file when explicitly requested.
  - `AttachToFdRequiresSeals`: behavior depends on `HasMemfdSupport()`.
  - `CreateAndMap`: verifies shared visibility across duplicated FDs and unmapping independence.
- Dependencies:
  - Temp-file/file-utils helpers, VM mapping test utils, memfd detection, GTest.
- Integration role:
  - Encodes the expected contract used by producer/service IPC shared-memory setup.
- Risks:
  - Platform-gated to Linux/Android/Apple in this file; other supported platforms in production code are not covered by these tests here.
- Study notes:
  - The tests make the seal policy much clearer than comments alone, especially the “required if supported” behavior.
