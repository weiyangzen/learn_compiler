# Research: sources/systemtap/bpf-shared-globals.h

Source group: `group-007644-36f965a76175`
Grouped report: `Docs/researches/groups/group-007644-36f965a76175_research.md`

## `sources/systemtap/bpf-shared-globals.h`
- Provides definitions for `bpf::globals` static members and serialization helpers shared between the translator and `stapbpf`.
- Important symbols:
  - `globals::stat_fields` currently includes `"count"` and `"sum"`.
  - `globals::stat_iter_field = "count"`.
  - `intern_stats_map` / `deintern_stats_map`.
  - `intern_foreach_info` / `deintern_foreach_info`.
- Dependencies: requires `globals` from `bpf-internal.h`; uses STL containers/algorithms and `assert`.
- Integration role: establishes the stable field ordering used when serializing aggregate-stat metadata and foreach-loop configuration into `.bo`-related data structures.
- Risks:
  - This header contains out-of-class definitions of static data and functions; if included by multiple translation units without a single-definition strategy, it risks ODR/linkage problems.
  - `intern_stats_map` asserts every declared stat field exists in the source map.
  - `deintern_foreach_info` asserts exact field count, so metadata version skew is not tolerated yet.
- Study notes: this file is small but ABI-relevant because ordering in `stat_fields` and `interned_foreach_info` directly shapes serialized metadata.
