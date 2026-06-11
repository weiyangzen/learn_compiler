# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/test/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/test/BUILD.gn`
Defines BOLT lit config generation, aggregate test prerequisites, and `check-bolt`. Important configuration includes `BOLT_TARGETS_TO_BUILD`, explicit tool paths, host-arch mapping, and always-dirty `run-lit` outputs. It wires the BOLT test suite into GN; risk is environment/path skew versus CMake and incomplete runtime coverage (`BOLT_ENABLE_RUNTIME=0`).
