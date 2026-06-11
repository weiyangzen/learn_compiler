# Research: sources/perfetto/test/stress_test/stress_producer.cc

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/stress_producer.cc`
- Purpose: standalone producer process that registers `perfetto.stress_test` and emits synthetic `TestEvent` packets according to a `StressTestConfig` read from stdin.
- Important symbols: global `g_cfg`, `StressTestDataSource`, nested `Worker`, `WorkerMain`, `FillPayload`, `kBufferExhaustedPolicy = kStall`. Packet contents include timestamp, `seq_value`, `counter`, `is_last`, and nested payload data.
- Dependencies/integration: uses Perfetto tracing client API, generated `StressTestConfig`, and `test_event.pbzero`. The runner launches many copies of this binary and later validates deterministic sequence/payload rules.
- Risks/study notes: `quit_` is not explicitly initialized in the constructor and is first set in `Start()`, so lifecycle assumptions matter. There is also an apparent typo/bug in `main`: `cfg.shmem_size_kb()` is assigned to `args.shmem_page_size_hint_kb` instead of a size field.
