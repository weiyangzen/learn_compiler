# Research: sources/perfetto/gn/standalone/sanitizers/vars.gni

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/sanitizers/vars.gni`
- Central sanitizer/fuzzer args file declaring booleans like `is_asan`, `is_tsan`, `is_fuzzer`, `use_libfuzzer`, `link_fuzzer`, and derived `using_sanitizer`. It also contains platform/compiler assertions.
- Integration role is global feature selection across toolchain and libc++ logic. Risks: `using_sanitizer` is restricted to `default_toolchain`, so host tools are intentionally unsanitized unless explicitly changed.
