# Research: sources/mold/test/arch-riscv64-obj-compatible.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-obj-compatible.sh`
Negative ABI compatibility test: manually zeroing `e_flags` simulates FP ABI mismatch, and link must fail with the expected message. This protects object compatibility checks before linking.
