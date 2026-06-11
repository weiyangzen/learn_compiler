# Research: sources/perfetto/gn/standalone/run_java_protoc.py

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/run_java_protoc.py`
- Wrapper around `protoc --java_out` that computes the transitive import closure from root protos by parsing `import "..."` lines and only following imports under `protos/perfetto/`. It then invokes `protoc` on the full closure and touches a stamp file.
- Integration solves the fact that `protoc` only emits for command-line roots. Risks: import parsing is regex-based and intentionally narrow, missing files are silently skipped during closure building, and only the `protos/perfetto/` subtree participates.
