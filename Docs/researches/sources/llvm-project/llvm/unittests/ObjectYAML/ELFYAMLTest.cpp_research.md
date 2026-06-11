# Research: sources/llvm-project/llvm/unittests/ObjectYAML/ELFYAMLTest.cpp

Source group: `group-007253-853c72b2e067`
Grouped report: `Docs/researches/groups/group-007253-853c72b2e067_research.md`

## `sources/llvm-project/llvm/unittests/ObjectYAML/ELFYAMLTest.cpp`
Purpose: checks YAML-generated ELF relocation records for VE and their type-name round-trip.
Important symbols: templated `toBinary<ELF64LE>`, `RelocationRef::getTypeName`, relocation enums `R_VE_*`.
Dependencies: `llvm/Object/ELF*.h`, `yaml2obj`, YAML traits, LLVM error support.
Integration role: guards ObjectYAML’s ability to materialize ELF relocations so later object APIs decode them with correct target-specific names.
Risks: only exercises VE and only one relocation section; broader ELF YAML behavior lives elsewhere.
Study notes: useful as a concise pattern for YAML-to-ELF-to-API round trips without going through full object toolchains.
