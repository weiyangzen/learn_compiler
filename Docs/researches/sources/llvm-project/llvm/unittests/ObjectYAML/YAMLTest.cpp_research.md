# Research: sources/llvm-project/llvm/unittests/ObjectYAML/YAMLTest.cpp

Source group: `group-007253-853c72b2e067`
Grouped report: `Docs/researches/groups/group-007253-853c72b2e067_research.md`

## `sources/llvm-project/llvm/unittests/ObjectYAML/YAMLTest.cpp`
Purpose: tests generic ObjectYAML helpers: `BinaryRef` emission and unknown-key handling in YAML input.
Important symbols: local `BinaryHolder`, `MappingTraits<BinaryHolder>`, `yaml::Input::setAllowUnknownKeys`.
Dependencies: `llvm/ObjectYAML/YAML.h`, YAML traits, `gtest`.
Integration role: low-level behavior test for YAML mapping infrastructure used by higher-level format schemas.
Risks: minimal coverage; only one mapped field type is exercised.
Study notes: confirms default parsing is strict on unknown keys, but callers can opt into permissive mode.
