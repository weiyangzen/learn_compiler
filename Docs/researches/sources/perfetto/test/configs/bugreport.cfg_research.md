# Research: sources/perfetto/test/configs/bugreport.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/bugreport.cfg`
Purpose: bugreport-eligible trace preset. Important config: `bugreport_score: 100`, 10-minute duration, ring buffer, selected scheduler/power ftrace events, and `linux.process_stats`. Dependencies: bugreport save/clone plumbing and standard probes. Integration role: baseline for bugreport trace capture workflows. Risk/study note: no explicit file-writing settings; bugreport collection behavior depends on CLI/service bugreport paths.
