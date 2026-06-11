# Research: sources/perfetto/src/shared_lib/BUILD.gn

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/shared_lib/BUILD.gn`
Purpose: build graph for the C shared-library-facing Perfetto implementation.

- Important configuration: `source_set("for_testing")`, `source_set("shared_lib")`, `shared_library("libperfetto_c")`, optional `static_library("libperfetto_c_headers")`.
- Dependencies: public headers, protozero includes, tracing client API, `track_event`, `base`, `default_deps`; conditional `assert_no_deps` against Abseil in some builds.
- Integration role: separates implementation, test-only reset helpers, and exported C shared library packaging.
- Risks: `PERFETTO_SHLIB_SDK_IMPLEMENTATION` must be consistent across compilation units. The empty-header-only static library is generator-only because Windows `lld-link` rejects empty archives.
- Study notes: this is the main ABI assembly point for the shared library subset.
