# Research: sources/perfetto/test/configs/scm.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/scm.cfg`
Purpose: narrow config for SCM tracepoints. Important config: one ring buffer, `linux.ftrace` with `scm/scm_call_start` and `scm/scm_call_end`, 10-second duration. Dependencies: kernel exposing those SCM tracepoints. Integration role: specialized fixture for secure monitor call tracing. Risk/study note: very platform-specific.
