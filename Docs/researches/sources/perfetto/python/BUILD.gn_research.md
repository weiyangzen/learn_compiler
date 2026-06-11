# Research: sources/perfetto/python/BUILD.gn

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/BUILD.gn`
Purpose: source-of-truth GN build definitions for the Python package/tooling subset shown here.

Important symbols/configuration: defines Python libraries for table generation, SQL processing, diff tests, trace processor APIs, URI resolvers, batch processing, and example binaries. `trace_processor_py_no_resolvers` bundles descriptor data and `..:trace_processor_shell`.

Dependencies/integration: feeds the generated Bazel `BUILD` and establishes the module graph used in-repo. Compared with Bazel, this file includes additional target `trace_processor_diff_tests`.

Risks/study notes: GN/Bazel parity needs attention; some target names differ (`trace_processor_stdlib_docs` vs `sql_processing`). Data dependencies are runtime-critical for descriptor-based APIs.
