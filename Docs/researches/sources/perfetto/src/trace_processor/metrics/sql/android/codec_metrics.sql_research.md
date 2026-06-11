# Research: sources/perfetto/src/trace_processor/metrics/sql/android/codec_metrics.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/codec_metrics.sql`
This is a large codec-analysis metric combining CPU usage, per-slice latency, codec-thread identification, and power-rail energy into `AndroidCodecMetrics`. Important dependencies are `android/android_cpu.sql`, `android/android_powrails.sql`, included CPU/slice helper modules, utility functions `extract_codec_string*`, static `trace_trait_table`, aggregation tables like `codec_slices`, `codec_slice_cpu_running`, `latency_codec_slices`, `cpu_cycles_runtime`, `codec_power_mw`, and final `codec_metrics_output`. Risks/study notes: matching is largely string-driven, several views group by coarse names while selecting `utid`/`upid` (`core_type_proto_per_thread_name`, `android_codec_process`) which can be nondeterministic if multiple matching threads exist, binder thread names are collapsed to `"binder"`, and the `FULL JOIN` on normalized slice/process/thread names can leave partially populated rows.
