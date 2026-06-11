# Research: sources/llvm-project/llvm/utils/lit/lit/TestingConfig.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/TestingConfig.py`
Defines mutable suite/local configuration state and the default environment bootstrap. `fromdefaults()` seeds PATH, sanitizer/tool env passthrough, platform-specific variables, and initial features; `load_from_path()` executes arbitrary `lit.cfg` Python; `recursiveExpansionLimit` validates substitution recursion policy. Integration role: discovery loads these configs and TestRunner consumes fields like `environment`, `substitutions`, `pipefail`, `parallelism_group`, and retry settings. Risk: config scripts run with full Python `exec`, so behavior is intentionally dynamic and hard to statically reason about.
