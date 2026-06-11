# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/config-map-discovery/driver.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/config-map-discovery/driver.py`
Harness for discovery remapping tests. It normalizes a main config path, builds builtin param `config_map`, rewrites `sys.argv`, and invokes `lit.main.main()` so discovery loads an alternate config instead of the original.
