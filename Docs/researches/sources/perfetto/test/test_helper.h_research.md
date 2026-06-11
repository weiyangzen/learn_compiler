# Research: sources/perfetto/test/test_helper.h

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/test_helper.h`
- Purpose: declares the integration-test support layer used across Perfetto tests, including environment cleanup, in-process service hosting, fake producers, probes producer wrapper, and subprocess-fork helper `Exec`.
- Important symbols/configuration: `kDefaultTestTimeoutMs = 30000`, `TestEnvCleaner`, `ServiceThread`, `ProbesProducerThread`, `FakeProducerThread`, `TestHelper`, and non-Windows `Exec`. `TestHelper::Mode` selects `kStartDaemons` vs `kUseSystemService`.
- Dependencies/integration: ties together tracing IPC, shared-memory implementations, fake producer, default socket selection, and OS-specific service/probe startup.
- Risks/study notes: environment variable handling is central to isolation; many helpers assume move-only or single-use semantics. `Exec` exists specifically to avoid `fork()+threads` deadlock hazards, which is a key design constraint for these tests.
