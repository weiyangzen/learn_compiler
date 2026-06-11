# Research: sources/perfetto/protos/perfetto/config/profiling/perf_event_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/profiling/perf_event_config.proto`
Defines the main traced-perf sampling schema: `PerfEventConfig`, nested `CallstackSampling`/`Scope`, and `UnwindMode`. It depends on `common/perf_events.proto` for `PerfEvents.Timebase`, and exposes both modern fields (`timebase`, `followers`, `target_cpu`, `cpuid`) and a large deprecated compatibility surface. Integration-wise this is the ABI between trace configs and perf profiling producers; the biggest risks are version-sensitive semantics (`unwind_state_clear_period_ms`, Android-version-dependent `target_cmdline` matching), expensive unwinding defaults, and keeping deprecated fields out of new configs.
