# Research: sources/perfetto/src/trace_processor/util/elf/BUILD.gn

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/elf/BUILD.gn`
Purpose: defines the `source_set("elf")` target for binary-format helpers. Configuration is minimal: sources are `binary_info.cc`, `binary_info.h`, and `elf.h`; deps pull in default Perfetto deps plus base/ext-base support. Integration role: isolates ELF/Mach-O parsing utilities into a reusable trace processor subtarget. Risk/study note: there are no tests or optional deps declared here, so platform or parser coverage has to come from external targets.
