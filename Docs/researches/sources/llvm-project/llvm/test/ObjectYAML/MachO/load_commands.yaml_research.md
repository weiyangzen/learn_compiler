# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/load_commands.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/load_commands.yaml`
Purpose: broad round-trip coverage for many Mach-O load command kinds in a realistic executable skeleton. Important configuration includes four `LC_SEGMENT_64`s plus dyld info, symtab/dysymtab, dylinker/dylib, UUID, versioning, entry point, function starts, and data-in-code. Study note: use this as the baseline map of how ObjectYAML names common Mach-O command fields.
