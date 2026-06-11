# Research: sources/mold/third-party/tbb/src/tbb/version.cpp

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbb/version.cpp`
Minimal runtime version export for TBB.

- Important symbols/configuration: `TBB_runtime_interface_version()` returns `TBB_INTERFACE_VERSION`; `TBB_runtime_version()` returns a static `TBB_VERSION_STRING`.
- Dependencies: `oneapi/tbb/version.h` supplies the version macros.
- Integration role: exposes a stable C ABI for consumers/tools to query linked runtime version information without depending on C++ name mangling.
- Risks: essentially none in this file; ABI correctness depends on macro definitions staying consistent with the built library.
- Study notes: useful as an anchor when tracing how TBB publishes runtime identity to external binaries.
