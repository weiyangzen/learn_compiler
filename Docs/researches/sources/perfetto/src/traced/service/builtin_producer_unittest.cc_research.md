# Research: sources/perfetto/src/traced/service/builtin_producer_unittest.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/service/builtin_producer_unittest.cc`
- Purpose: verifies property toggling/refcount behavior for lazy sources and idempotent sysprop-guard initialization.
- Important symbols/config: `MockBuiltinProducer`; `base::TestTaskRunner`; parameterized tests over `should_enable`; repeated `SetupDataSource`/`StopDataSource` loops validate no duplicate property writes.
- Dependencies: Android sysprop guard generated config, gMock sequencing and checkpoints.
- Integration role: codifies intended producer control-plane semantics without needing Android system-property APIs.
- Risks surfaced: stop-delay behavior is tested with `lazy_stop_delay_ms=0`, so tests cover sequencing/generation, not real-time delay robustness.
