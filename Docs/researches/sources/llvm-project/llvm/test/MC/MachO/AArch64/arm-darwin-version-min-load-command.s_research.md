# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/arm-darwin-version-min-load-command.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/arm-darwin-version-min-load-command.s`
Mach-O header test for Darwin AArch64 triples, validating when `LC_BUILD_VERSION` is emitted and what `platform`/`minos` values are derived from the target triple for macOS, iOS, simulators, Mac Catalyst, DriverKit, and xros. Integration-wise this is object-header policy coverage, not instruction encoding.
