# Research: sources/mold/lib/glob.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/glob.cc`
- Purpose: high-performance multi-pattern glob matcher combining a custom bitvector NFA engine and Aho-Corasick fast path.
- Important symbols: `parse_glob`, `MultiGlob::add/compile/find`, `Glob::add/find`; supports `*`, `?`, bracket classes/ranges, escapes, negation via `!` or `^`.
- Dependencies/integration: depends on `Bitvector`, `AhoCorasick`, `ranges::stable_sort`, `std::once_flag`; used for symbol pattern matching in version scripts and dynamic lists.
- Risks/study notes: invalid glob syntax returns `false` from `add`; match priority is encoded by sorting patterns by descending associated value and returning the first accepting terminal bit.
