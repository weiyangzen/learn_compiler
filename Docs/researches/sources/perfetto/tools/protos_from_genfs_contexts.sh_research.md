# Research: sources/perfetto/tools/protos_from_genfs_contexts.sh

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/protos_from_genfs_contexts.sh`
- Purpose: maps SELinux `genfs_contexts` tracing event paths to candidate ftrace proto files.
- Important symbols: shell pipeline filters `u:object_r:debugfs_tracing:s0`, extracts basenames, checks `protos/perfetto/trace/ftrace/$f.proto`, otherwise searches test-data `events/.../format` paths to derive event names.
- Dependencies/integration: tied to checked-in ftrace test data and proto naming conventions.
- Risks/study notes: heavy use of unquoted command substitutions makes whitespace-sensitive behavior fragile; logic is heuristic and can emit `# MISSING` markers rather than failing.
