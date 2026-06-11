# Research: sources/perfetto/src/trace_processor/plugins/critical_path/tables.py

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/critical_path/tables.py`
Defines generated table schema `CriticalPathWalkTable` exposed as `__intrinsic_critical_path_walk_out`, with high-performance writable columns for root/depth/timing/blocker hierarchy. This file is the ABI surface between the C++ walker and SQL consumers.
