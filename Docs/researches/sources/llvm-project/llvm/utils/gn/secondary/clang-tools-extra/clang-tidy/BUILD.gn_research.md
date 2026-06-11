# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-tidy/BUILD.gn`
Builds core `clangTidy`, generates `clang-tidy-config.h`, and aggregates all check modules via `all-checks`. Important knobs are `clang_tidy_enable_static_analyzer` and always-on query-based custom checks; this target is the hub for diagnostics, options, profiling, and modular check registration. Risk is feature skew when config generation and module aggregation diverge.
