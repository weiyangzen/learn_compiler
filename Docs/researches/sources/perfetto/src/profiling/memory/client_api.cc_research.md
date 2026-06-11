# Research: sources/perfetto/src/profiling/memory/client_api.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/client_api.cc`
- Purpose: implements the public C heap profiling API (`perfetto/heap_profile.h`) and global session/heap state around a shared `Client`.
- Important symbols: internal `AHeapInfo` stores callbacks, `Sampler`, readiness/enabled flags, and adaptive-sampling thresholds; `g_client_arr` uses placement-new to avoid static init ordering issues; `g_client_lock` is a custom spinlock protecting the shared client and sampler decisions.
- Dependencies: public API header plus internal `Client`, `Sampler`, `ScopedSpinlock`, `UnhookedAllocator`, `ConstructClient` factory hook, `GetHeapSamplingInterval` from wire-protocol-facing config helpers.
- Integration role: bridges application-facing heap registration/reporting into the lower-level `Client`. It also manages lifecycle across session init, shutdown, heap enable/disable callbacks, and atfork cleanup.
- Risks: callbacks intentionally run unlocked to avoid deadlocks, which creates state-transition subtlety; global arrays cap heap count at 256; fork handling is deliberately leaky in the child to stay safe under hostile multithreaded forks.
- Study notes: `AHeapProfile_reportAllocation` performs sampling under lock, copies out a shared_ptr, unlocks, then records the sample. Adaptive sampling doubles the interval and emits `RecordHeapInfo` updates when shared-memory availability drops below threshold.
