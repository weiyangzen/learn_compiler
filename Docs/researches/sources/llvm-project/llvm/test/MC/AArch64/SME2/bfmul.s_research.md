# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmul.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmul.s`
Positive coverage for `bfmul` requiring both `+sme2` and `+sve-bfscale`. It tests 2-register and 4-register grouped lists in list-single and list-list forms, with canonical spacing in `CHECK-INST` and raw byte locking in `CHECK-ENCODING`. The dual feature requirement is the most important configuration detail, and `CHECK-ERROR` confirms both are required. Study note: unlike many SME2 tests here, this instruction operates on grouped Z registers directly rather than ZA tiles.
