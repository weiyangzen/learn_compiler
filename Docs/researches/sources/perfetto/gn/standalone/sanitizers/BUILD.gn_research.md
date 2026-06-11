# Research: sources/perfetto/gn/standalone/sanitizers/BUILD.gn

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/sanitizers/BUILD.gn`
- Defines sanitizer build plumbing: `group("deps")` for executable link deps, `copy` rules for Android runtime libraries and ignorelist propagation, `config("sanitizers_cflags")` for compile instrumentation, and `config("sanitizers_ldflags")` for link-time sanitizer runtimes.
- Important detail is `exec_script("//gn/standalone/hash_file.py", ...)` injecting `PERFETTO_SANITIZERS_IGNORELIST_HASH` so `ccache` notices ignorelist edits. Risks: compile and link sanitizer selections intentionally differ in some cases (`lsan` links `asan`), and Android runtime handling depends on shared vs static sanitizer runtime layout.
