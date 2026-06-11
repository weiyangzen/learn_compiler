# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_template_helpers.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_template_helpers.h`
- Purpose: large grab-bag of template metaprogramming, portability shims, trait detection, pack storage, RAII helpers, and callable/introspection utilities used across TBB internals.
- Important symbols: `void_t`, `supports`, `select_size_t_constant`, `punned_cast`, `padded`, `index_sequence` fallback, `conjunction`/`disjunction` fallbacks, allocator-detection traits, `pack_element`, `raii_guard`, `try_call`, `stored_pack`, `dependent_bool`, `argument_type_of`, `type_identity`.
- Dependencies/integration: heavily reused by other headers in this work item, especially `_segment_table.h`, `_utils.h`, `_pipeline_filters.h`, and `enumerable_thread_specific.h`.
- ABI/implementation notes: mostly compile-time only, but `punned_cast` deliberately bypasses aliasing rules and `stored_pack` materially affects object layout/argument lifetime by decaying and storing copies.
- Risks: broad utility headers like this become hidden coupling points. `punned_cast`, custom logical traits, and hand-rolled callable detection are especially important to audit when modernizing compiler support.
