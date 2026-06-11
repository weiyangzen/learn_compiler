# Research: sources/perfetto/gn/standalone/libc++/BUILD.gn

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/libc++/BUILD.gn`
- Defines a `config("config")` and `group("deps")` gated by `use_custom_libcxx`. The config disables standard C++ include/lib defaults, points includes at checked-in `libcxx`/`libcxxabi`, adds debug-only lightweight libc++ assertions, and links `dl`.
- Integration role is to switch standalone builds onto checked-in libc++ and avoid simultaneous `libstdc++`/`libc++` linkage. Risk surface is ABI/linker sensitivity: `-nostdinc++` and `-nostdlib++` make the build rely entirely on the configured prefixes.
