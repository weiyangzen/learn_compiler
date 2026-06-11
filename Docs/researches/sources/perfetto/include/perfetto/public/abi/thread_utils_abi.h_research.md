# Research: sources/perfetto/include/perfetto/public/abi/thread_utils_abi.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/thread_utils_abi.h`
- Purpose: ABI-stable thread-id typedef selection and thread-id getter.
- Key symbols: platform-specific `PerfettoThreadId`; `PerfettoGetThreadIdImpl`.
- Dependencies/integration: wrapped by public thread utilities elsewhere; portable typedef logic is encoded here.
- Risks/study notes: returned type width/representation vary significantly by platform (`pid_t`, `uint64_t`, `pthread_t`, zircon koid), so consumers must not assume cross-platform comparability beyond equality use.
