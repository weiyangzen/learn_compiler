# Research: sources/perfetto/buildtools/expat/include/BUILD

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/buildtools/expat/include/BUILD`
- Purpose: Bazel header-only wrapper exposing `expat_config.h`.
- Important configuration: `cc_library(name = "expat_config", hdrs = ["expat_config.h"], includes = ["."])` with public visibility.
- Dependencies/integration: provides the generated-style config header to Bazel consumers that need Expat compile-time feature macros.
- Risks: the header contents are platform-assumptive; public visibility makes that config easy to consume in unintended contexts.
- Study notes: this is a Bazel-side counterpart to GN’s expat configuration concerns.
