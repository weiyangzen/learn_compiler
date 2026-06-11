# Research: sources/llvm-project/llvm/test/MC/MachO/darwin-version-min-load-command.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/darwin-version-min-load-command.s`
Purpose: broad policy test for inferred Darwin min-version/load-command emission from triples. It distinguishes legacy `LC_VERSION_MIN_*` for older triples, `LC_BUILD_VERSION` for newer platform spellings/simulators/macCatalyst/driverkit, and absence of version-min for plain `apple-darwin`. Integration role: high-value coverage for target-triple-to-load-command policy.
