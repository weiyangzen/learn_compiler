# Research: sources/perfetto/.github/workflows/bazel-tests.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/bazel-tests.yml`
- Purpose: reusable Bazel CI workflow that builds main targets and runs a smoke test using produced binaries.
- Key symbols/deps: configures Bazel disk cache under `/tmp/cache`, enables cache GC flags, builds `//:all` and `//python:all`, then runs `traced`, `traced_probes`, `perfetto`, and `trace_processor_shell`.
- Integration/risk/study: validates the Bazel build path independently from GN/Ninja; cache GC policy and long-lived background processes are the main operational points to watch.
