# Research: sources/perfetto/test/configs/ftrace_with_ksyms.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/ftrace_with_ksyms.cfg`
Purpose: ftrace config explicitly testing kernel symbolization. Important config: `perfetto.metatrace` first, `symbolize_ksyms: true`, selected `kmem`, `sched_blocked_reason`, and workqueue events, plus `linux.process_stats`. Dependencies: kernel symbol access and metatrace support. Integration role: fixture for verifying `ksyms` parsing/recording. Risk/study note: comments show ordering matters because early symbol-parse metatrace events are expected.
