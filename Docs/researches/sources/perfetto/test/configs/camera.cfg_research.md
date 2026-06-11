# Research: sources/perfetto/test/configs/camera.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/camera.cfg`
Purpose: Android camera performance config combining scheduler, LMK, atrace, and memory signals. Important config: single large ring buffer, focused ftrace events, `atrace_apps: "com.google.android.GoogleCamera"` and `"lmkd"`, atrace categories `camera/am/ss`, plus `linux.process_stats`. Dependencies: Android app atrace support and kernel tracepoints. Integration role: workload-specific preset for camera debugging. Risk/study note: comments document analysis intent well; portability is limited by app/package and kernel event availability.
