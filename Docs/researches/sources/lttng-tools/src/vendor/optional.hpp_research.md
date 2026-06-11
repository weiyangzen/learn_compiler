# Research: sources/lttng-tools/src/vendor/optional.hpp

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/src/vendor/optional.hpp`
- Vendored `optional-lite` single-header implementation; provides `nonstd::optional` and aliases to `std::optional` when C++17 `<optional>` is available and selected.
- Key configuration macros are `optional_CONFIG_SELECT_OPTIONAL`, `optional_CONFIG_NO_EXCEPTIONS`, `optional_CONFIG_NO_EXTENSIONS`, and the alignment controls (`optional_CONFIG_MAX_ALIGN_HACK`, `optional_CONFIG_ALIGN_AS`). The header also backfills `in_place` types, feature-detection macros, and SFINAE helpers.
- Core implementation pieces are `detail::storage_t<T>` for manual lifetime management, `nullopt_t`/`nullopt`, `bad_optional_access`, and the templated `optional<T>` with relational operators, `make_optional`, and `std::hash` specialization.
- Integration role is portability insulation for the rest of `lttng-tools`: code can use `nonstd::optional` uniformly across old/new compilers. Main risks are macro-heavy compiler branching, manual storage/alignment code on pre-C++11 paths, and behavior differences between the std-backed and fallback implementations.
