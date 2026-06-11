# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfclamp-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfclamp-diagnostics.s`
Negative tests for `bfclamp` under `+sme2,+sve-b16b16`, checking vector-list legality for 2- and 4-register tuples and operand-width rules for the scalar clamp inputs. Its integration role is to pin down parser behavior for list cardinality/alignment and `.h`-typed operands; risk is exact-text coupling to diagnostics.
