# Research: sources/systemtap/runtime/linux/perf.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/perf.h`
Purpose: declares the perf probe descriptor and perf runtime entry points. Key symbols/deps: `struct stap_perf_probe` containing `perf_event_attr`, callback, probe metadata, `events`/`per_thread_event` union, `system_wide`, `task_finder`, `cb_lock`. Integration/risk/study: central type shared by perf builder/runtime; layout choices directly match logic in `perf.c`.
