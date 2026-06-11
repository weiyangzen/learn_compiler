# Research: sources/llvm-project/llvm/test/TableGen/HwModeEncodeAPInt.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/HwModeEncodeAPInt.td`
Purpose: tests encoder generation for `EncodingByHwMode` when instruction encodings are 128-bit `APInt`s. Important symbols are `ModeA/B/C`, four `fooTypeEnc*` records, and instructions `foo`, `bar`, `baz`, `unrelated`; dependency is emitter generation from `Target.td`. Integration role: verifies per-mode `InstBits` tables, mode-directed switch dispatch, 128-bit scratch widening, operand bit insertion at different offsets, and no unnecessary hw-mode lookup for mode-agnostic instructions. Risk/study note: especially relevant for wide encodings and sparse mode coverage (`baz` only in `ModeB`).
