# Research: sources/perfetto/gn/protozero_descriptor_diff.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/protozero_descriptor_diff.gni`
Action template that runs the host-built `protozero_descriptor_diff` binary via `run_binary.py` to produce a descriptor delta file between two generated descriptor targets. It handles host executable suffixes, build-mode-specific `_gen` naming, and emits metadata recording minuend/subtrahend labels. Integration role is schema-diff automation; study note: correctness depends on precise target-gen-dir path construction for descriptor outputs.
