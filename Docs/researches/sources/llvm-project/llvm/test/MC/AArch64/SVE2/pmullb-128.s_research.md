# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb-128.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb-128.s`
Purpose: positive encode/decode coverage for `pmullb z*.q, z*.d, z*.d` under alternate feature spellings (`+sve2-aes`, `+sve2,+sve-aes`, `+ssve-aes,+sve-aes`). Integration role is especially important for feature-alias handling, proving multiple attribute combinations map to the same instruction availability. Study note: the required-feature diagnostic is phrased as `sve or ssve-aes sve-aes`, exposing LLVM’s feature-composition model.
