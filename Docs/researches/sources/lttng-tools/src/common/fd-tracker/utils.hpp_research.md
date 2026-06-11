# Research: sources/lttng-tools/src/common/fd-tracker/utils.hpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/fd-tracker/utils.hpp`
Declares the helper wrappers that integrate common resources with the fd tracker. The exposed API covers closing a single fd, opening/closing tracked pipes, opening/cleaning tracked poll objects, and creating tracked directory handles. Dependencies are the directory-handle, poll compatibility, and fd-tracker headers. Integration role: this is convenience glue so callers do not need to write per-resource callback shims repeatedly. Study note: these helpers are mostly about correct accounting and cleanup sequencing, not new resource semantics.
