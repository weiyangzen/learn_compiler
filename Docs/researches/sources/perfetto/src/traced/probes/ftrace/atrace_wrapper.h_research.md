# Research: sources/perfetto/src/traced/probes/ftrace/atrace_wrapper.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/ftrace/atrace_wrapper.h`
Defines the abstract `AtraceWrapper` contract and concrete `AtraceWrapperImpl`. The interface exposes runtime capability checks plus `RunAtrace(args, errors)` for higher-level configuration code. Study note: comments explain why pre-P sideloaded devices cannot safely use `--only_userspace`, which is the main reason this abstraction exists.
