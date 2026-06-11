# Research: sources/perfetto/src/traced/probes/filesystem/file_scanner.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/file_scanner.cc`
Implements depth-first-ish directory traversal over root directories, with blocking `Scan()` and task-runner-driven chunked `Scan(task_runner)` modes. `Step()` opens directories lazily, skips `.`/`..`, rejects symlinked current directories via `fstat(dirfd)`, reports entries to a `Delegate`, and pushes subdirectories back onto `queue_`; returning `false` from `OnInodeFound` aborts the scan. Risks include partial type information (`DT_UNKNOWN` becomes `UNKNOWN` without fallback `stat`) and reliance on queue ordering for traversal determinism.
