# Research: sources/perfetto/test/configs/ftrace.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/ftrace.cfg`
Purpose: broad, heavy ftrace tracing preset plus process/inode/metatrace coverage. Important config: 64 MB ring buffer, very large event allowlist, `linux.inode_file_map` scan mapping, `perfetto.metatrace`, explicit producer SHM sizing, 10-second duration. Dependencies: traced probes, inode scan support, metatrace producer, and many kernel tracepoints. Integration role: comprehensive kernel/userspace correlation config. Risks/study notes: high verbosity/overhead, strong kernel-version dependence, and large scan scope under `/data`.
