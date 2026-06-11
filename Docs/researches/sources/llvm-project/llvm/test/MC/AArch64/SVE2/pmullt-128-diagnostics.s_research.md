# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt-128-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt-128-diagnostics.s`
Purpose: negative validation for the AES-related 128-bit `pmullt` form under `+sve2-aes`, rejecting invalid `.q` width usage and MOVPRFX hazards. Integration role mirrors the `pmullb-128` diagnostics but for the top-half variant. Study note: the file is mostly about feature-scoped legality rather than rich operand-space checking.
