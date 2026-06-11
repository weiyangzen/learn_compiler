# Research: sources/llvm-project/llvm/unittests/Support/Threading.cpp

Source group: `group-007261-6340bf4fa552`
Grouped report: `Docs/researches/groups/group-007261-6340bf4fa552_research.md`

## `sources/llvm-project/llvm/unittests/Support/Threading.cpp`
- Purpose: validates miscellaneous threading utilities: hardware/physical concurrency reporting and the `llvm::thread` wrapper.
- Important symbols: `isThreadingSupportedArchAndOS`, `heavyweight_hardware_concurrency`, `hardware_concurrency`, `get_physical_cores`, and local `Notification` for cross-thread synchronization.
- Coverage highlights: physical concurrency never exceeds logical concurrency; `get_physical_cores()` returns positive values on supported OS/arch combinations and `-1` elsewhere; detached-thread and joined-thread execution paths; Apple-only stack-size regression.
- Dependencies: `Threading.h`, `thread.h`, `llvm-config.h`, `TargetParser/Host.h`, `Triple.h`, `gtest`.
- Integration role: codifies cross-platform expectations for LLVM’s thread support layer, which higher-level scheduling code relies on.
- Risks/study notes: support matrix is explicitly hand-curated and may lag new platforms; `Notification::wait` uses a 5-second timeout to avoid hanging tests, so failures can be environmental as well as logical.
