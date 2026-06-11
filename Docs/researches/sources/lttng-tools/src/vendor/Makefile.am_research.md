# Research: sources/lttng-tools/src/vendor/Makefile.am

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/vendor/Makefile.am`
- Purpose: vendor subtree build metadata.
- Key symbols/config: `SUBDIRS = msgpack fmt`; ships `mint.hpp`, `nlohmann/json.hpp`, `optional.hpp`, `REUSE.toml`; builds `argpar/libargpar.la` as a noinst convenience library from `argpar.c/.h/.hpp`.
- Dependencies/integration: packages bundled third-party headers/sources and one in-tree static helper library.
- Risks/study notes: only `argpar` is compiled here; other vendor components appear header-only or built in subdirs, so dependency tracing must include those subdirectories separately.
