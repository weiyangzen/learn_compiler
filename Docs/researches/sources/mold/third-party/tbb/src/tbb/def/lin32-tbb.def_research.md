# Research: sources/mold/third-party/tbb/src/tbb/def/lin32-tbb.def

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/def/lin32-tbb.def`
- Purpose: ELF version-script style export list for 32-bit Linux TBB shared objects.
- Important contents: exported mangled C++ ABI symbols grouped by implementation file, plus public version symbols `TBB_runtime_interface_version` and `TBB_runtime_version`.
- ABI detail: 32-bit signatures expose `unsigned int`/`j`-style manglings for allocation sizes, queue counts, and wait/notify APIs.
- Integration role: constrains shared-library symbol visibility so consumers bind only to intended runtime entry points.
- Risks: `local: *;` hides everything else, so mismatches between this file and actual compiled symbols break runtime linking; manual maintenance burden is high when signatures change.
