# Research: sources/perfetto/test/configs/heapprofd.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/heapprofd.cfg`
Purpose: native heap profiling config for Android `heapprofd`. Important config: two ring buffers, datasource `android.heapprofd`, `sampling_interval_bytes: 1`, target `process_cmdline: "adbd"`, and continuous dump settings. Dependencies: Android heapprofd producer and target process permissions. Integration role: example/test heap-profiler config. Risk/study note: sampling every byte is extremely expensive and suitable only for controlled testing.
