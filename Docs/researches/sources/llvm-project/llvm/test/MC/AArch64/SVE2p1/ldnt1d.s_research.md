# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1d.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1d.s`
Positive encoding/feature test for `ldnt1d` in x2/x4 list forms, with `lsl #3` register offset and `mul vl` addressing. It verifies exact bytes, objdump output, and unknown decoding when the feature is absent.

Integration role: exact-byte MC contract for non-temporal structured dword loads. Study note: read alongside `ldnt1b.s` to separate operand grammar from width-specific encoding bits.
