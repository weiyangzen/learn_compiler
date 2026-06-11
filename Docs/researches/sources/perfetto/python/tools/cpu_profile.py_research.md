# Research: sources/perfetto/python/tools/cpu_profile.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/cpu_profile.py`
Purpose: Android CPU profiling workflow that records a trace with `linux.perf`, optionally symbolizes it, and extracts pprof profiles via `traceconv`.

Important symbols/configuration: argument parser covers sampling frequency/duration, perf events, kernel frames, process-name matching, custom config, symbol annotation suppression, and output directory. `get_perfetto_config()` builds textual trace config dynamically, `record_trace()` pushes config and manages on-device tracing, and postprocessing uses `traceconv symbolize` and `traceconv profile --perf`.

Dependencies/integration: depends heavily on `adb`, Android T+ behavior, Perfetto prebuilts, and environment variable `PERFETTO_BINARY_PATH` for symbolization.

Risks/study notes: there is a visible bug in `get_perfetto_config()` where `kernel_config` is interpolated into event blocks before it is assigned. Process matching with `ps -A` uses a fixed field offset.
