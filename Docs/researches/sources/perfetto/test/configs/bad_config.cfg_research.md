# Research: sources/perfetto/test/configs/bad_config.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/bad_config.cfg`
Purpose: intentionally invalid/rejected config for negative-path testing. Important config: minimal ftrace trace with `START_TRACING` trigger and extremely large `trigger_timeout_ms: 900000000`. Dependencies: service-side config validation. Integration role: fixture for tests that need service rejection behavior rather than successful tracing. Risk/study note: comments state rejection is the intended outcome.
