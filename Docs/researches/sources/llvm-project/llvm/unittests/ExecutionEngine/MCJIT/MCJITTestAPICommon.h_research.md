# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITTestAPICommon.h

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITTestAPICommon.h`
- **Purpose:** Shared platform-gating and native-target initialization utilities for MCJIT API tests.
- **Important symbols/configuration:** `SKIP_UNSUPPORTED_PLATFORM` macro gates tests on `ArchSupportsMCJIT`, `OSSupportsMCJIT`, and `HostCanBeTargeted`; constructor initializes native target and asm printer, registers `AssumptionCacheTracker`, normalizes host triple, and appends `-elf` on Windows; vectors record supported/unsupported arch/OS/environment sets.
- **Dependencies:** LLVM target initialization, pass registry initialization, host triple detection, triple parsing, and ADT helpers.
- **Integration role:** Centralizes the logic that keeps MCJIT tests from running on known-unsupported hosts or toolchain configurations.
- **Risks:** The support lists are hand-maintained policy. The comment around `initializeAssumptionCacheTrackerPass` signals a non-obvious dependency that could be fragile.
- **Study notes:** Important context for interpreting skipped MCJIT tests: many are intentionally host-conditional, not universally expected to run.
