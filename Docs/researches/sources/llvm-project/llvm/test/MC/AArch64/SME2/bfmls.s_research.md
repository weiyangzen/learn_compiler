# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmls.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmls.s`
Positive encoding/round-trip coverage for `bfmls` gated by `+sme-b16b16`. It covers `vgx2`/`vgx4`, vector-list aliases, indexed-lane forms, and list-to-list forms, with `CHECK-INST` enforcing canonical pretty-printing and `CHECK-ENCODING` pinning byte sequences. Dependencies and integration match the standard MC/object/disassembly loop, including an explicit “feature missing” error and “unknown” decode when SME2 is disabled. Study note: compared with `bfmlal*`, this family accumulates into `za.h` and is feature-gated by the BF16B16 SME extension rather than generic SME2.
