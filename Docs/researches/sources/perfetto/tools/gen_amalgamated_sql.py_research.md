# Research: sources/perfetto/tools/gen_amalgamated_sql.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/gen_amalgamated_sql.py`
Purpose: bundle many SQL files into a single binary blob emitted as a C++ header array. Important symbols are `expand_inputs`, `pack_bundle`, CLI args `--output/--namespace/--gen-dir/--root-dir`, and use of `python.tools.cpp_blob_emitter`. Dependencies are the emitter helper and a specific wire format consumed by `SqlBundle`; `.txt` positional inputs are expanded as file lists. Integration role: build-time packaging tool for Perfetto SQL stdlib/modules into embeddable C++ assets. Risks: bundle layout is ABI-like for the consumer; path sorting is semantically important because package boundaries are inferred linearly, and bad `root_dir` detection is guarded by asserting no `../` in relative paths.
