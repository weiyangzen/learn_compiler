# Research: sources/lttng-tools/src/common/mint.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/mint.hpp`
- Purpose: public wrapper API for the vendored mint formatter plus convenience overloads and helpers that combine mint processing with existing `lttng::format()`/`print()`.
- Important symbols: overload sets for `mint`, `mint_escape`, `mint_escape_ansi`, and templates `mint_format()` / `mint_print()`.
- Dependencies: `common/format.hpp`, `std::string`, forwarding utilities, and the implementation in `mint.cpp`.
- Integration role: provides the common formatting entry points used by C++ code that wants markup-aware terminal output without depending directly on vendor types.
- Risks/study notes: inline overloads depend on `std::strlen()` but this header does not include `<cstring>` directly, so it relies on transitive includes; the API deliberately returns strings, which keeps formatting simple but may allocate repeatedly in hot paths.
