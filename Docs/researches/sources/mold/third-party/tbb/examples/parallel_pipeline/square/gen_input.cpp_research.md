# Research: sources/mold/third-party/tbb/examples/parallel_pipeline/square/gen_input.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_pipeline/square/gen_input.cpp`
- Purpose: Generates deterministic numeric input for the squaring pipeline if the file is missing.
- Key symbols: `INPUT_SIZE`, `gen_input`, `generate_if_needed`.
- Dependencies/integration: Called from `square.cpp` before pipeline execution; uses `access()`/`_access()` for existence checks.
- Risks/study notes: Simple sequential file generator; error handling is exception-based here, unlike many older examples.
