# Research: sources/perfetto/src/profiling/common/BUILD.gn

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/BUILD.gn`
- Purpose: build graph for shared profiling support libraries and tests.
- Important configuration: defines reusable source sets for unwind support, callstack trie/interner/interning output, proc helpers, producer authorization support, and profiler guardrails; `unittests` aggregates focused tests for these utilities.
- Dependencies/integration: common profiling code depends on base utilities, tracing core headers, `libunwindstack`, and package-list parsing from traced probes.
- Risks/study notes: this target cluster is the substrate for multiple profilers; the split between old `proc_utils` and newer `proc_cmdline` already exists in build topology.
