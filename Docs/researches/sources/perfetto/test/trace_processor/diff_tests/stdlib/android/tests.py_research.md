# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/tests.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/tests.py`
Purpose: broad Android stdlib regression suite covering many modules and helper functions.

- `AndroidStdlib(TestSuite)` is the main omnibus suite. It validates modules for battery stats, ANRs, binder, slices normalization, monitor contention, thread churn, F2FS IO, DVFS, app process starts, garbage collection, input, job scheduler, freezer, services, OOM adjuster, broadcasts, binder breakdowns, charging/job states, kernel wakelocks, device naming, suspend state, profiling-manager startup, and package lookup.
- Important patterns:
  - Synthetic `TextProto` traces encode parser contracts directly, e.g. battery stats `print` syntax, `clock_set_rate`, suspend events, package lists.
  - Large `DataPath(...)` traces validate full-stack joins and metrics on realistic data.
  - Many tests assert denormalized “reporting views” such as `android_binder_txns`, `android_input_events`, `android_job_scheduler_states`, `android_service_bindings`, and `android_garbage_collection_events`.
  - Several regression tests lock down edge cases: startup duration `-1`, multi-machine suspend/device handling, invalid vs valid OOM ranges for binder graph generation.
- Dependencies: extensive use of `DiffTestBlueprint`, `Csv`, `BinaryProto`, `PrintProfileProto`, real traces, and many stdlib `INCLUDE PERFETTO MODULE ...` statements.
- Integration role: this is the core compatibility net for Android-oriented Perfetto stdlib modules and dynamic graph/profile-producing SQL functions.
- Risks: file is dense and brittle. Exact durations, IDs, and stringified enum names make failures noisy after intended module improvements. One visible query in `test_garbage_collection` appears to omit a comma before `gc_ts`, so correctness there depends on actual parser acceptance in the underlying source context.
- Study note: read by module family, not top-to-bottom; each test method is a compact example of the input event grammar expected by a specific SQL module.
