# Research: sources/perfetto/test/configs/summary.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/summary.cfg`
Purpose: tiny config meant to align with `perfetto_log.proto` event summaries. Important config: one ring buffer, `linux.ftrace` with only `sched_switch`, `cpu_frequency`, `cpu_idle`, plus `linux.process_stats` and explicit producer name `perfetto.traced_probes`. Dependencies: standard probes. Integration role: likely summary/log-oriented test fixture. Study note: comments indicate external coupling to proto event expectations.
