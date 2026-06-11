# Research: sources/perfetto/protos/perfetto/config/qnx/qnx_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/qnx/qnx_config.proto`
QNX-specific tracing config with buffer/cache sizing and event-width controls in `QnxConfig`. It is standalone at the proto level and intended for `trace_qnx_probes`, per the comment. Main risks are operational rather than syntactic: negative/unbounded cache growth via `qnx_cache_max_pages = -1`, and performance/verbosity tradeoffs exposed as raw integers/bools.
