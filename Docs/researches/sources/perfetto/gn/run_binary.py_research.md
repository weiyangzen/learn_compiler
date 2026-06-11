# Research: sources/perfetto/gn/run_binary.py

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/run_binary.py`
Minimal Python trampoline that `subprocess.call`s its argv tail. Its only purpose is satisfying GN’s requirement that actions invoke scripts rather than raw binaries. Risk is essentially none; it is intentionally thin.
