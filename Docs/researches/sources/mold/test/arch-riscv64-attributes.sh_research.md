# Research: sources/mold/test/arch-riscv64-attributes.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-attributes.sh`
Checks `.riscv.attributes` propagation and merge preference. Linking one object preserves its architecture string; linking two objects with different vendor extension versions should reflect the later/combined stronger attribute set. This covers RISC-V attribute section synthesis.
