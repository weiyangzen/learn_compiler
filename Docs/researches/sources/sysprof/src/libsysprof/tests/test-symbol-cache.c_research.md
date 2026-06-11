# Research: sources/sysprof/src/libsysprof/tests/test-symbol-cache.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-symbol-cache.c`
- Focused GLib test suite for `SysprofSymbolCache`, covering interval lookup correctness, JIT-like dense single-address entries, and duplicate insertion/collision behavior.
- Important helpers: local `create_symbol()`, randomized insertion ordering, and explicit edge-case assertions at `begin-1`, `begin`, `end`, `end-1`, midpoint.
- Study note: best executable spec for how the interval tree interprets half-open symbol ranges and duplicate starts.
