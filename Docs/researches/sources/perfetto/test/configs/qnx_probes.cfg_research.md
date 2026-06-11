# Research: sources/perfetto/test/configs/qnx_probes.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/qnx_probes.cfg`
Purpose: QNX kernel tracing config. Important config: one discard buffer and datasource `qnx.kernel` with `qnx_config` knobs for kernel buffers, wide events, parser cache sizing, and trace-header buffer sizing. Dependencies: QNX-specific build/probe support. Integration role: non-Linux portability fixture. Risk/study note: only meaningful with the external `trace_qnx_probes` environment cited in comments.
