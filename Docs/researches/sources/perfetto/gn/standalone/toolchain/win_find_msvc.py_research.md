# Research: sources/perfetto/gn/standalone/toolchain/win_find_msvc.py

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/toolchain/win_find_msvc.py`
- Searches standard Windows SDK and Visual Studio install locations, picks the highest semantic version subdir containing expected libraries, and prints SDK base, SDK version, and MSVC path.
- It intentionally never fails hard so GN can still allow manual overrides. Risks: directory search is heuristic, limited to a fixed list of VS years/editions, and documentation typo/comments suggest this is utility code rather than a hardened locator.
