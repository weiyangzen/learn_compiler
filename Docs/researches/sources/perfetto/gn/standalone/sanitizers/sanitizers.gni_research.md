# Research: sources/perfetto/gn/standalone/sanitizers/sanitizers.gni

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/sanitizers/sanitizers.gni`
- Computes sanitizer runtime library naming and location from `is_asan`/`is_tsan`/`is_ubsan` plus target OS. It declares `sanitizer_lib_dir`, `sanitizer_lib`, and `sanitizer_lib_dir_is_static`.
- Integration feeds the `BUILD.gn` copy/link rules. Study note: Linux is special-cased to static archives and leaves `sanitizer_lib_dir` effectively unused.
