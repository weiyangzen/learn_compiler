# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sunpk-diagnostics.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sunpk-diagnostics.s`
- Purpose: negative parser/semantic test for `sunpk`.
- Important symbols/config: single `RUN` uses `not llvm-mc ... -mattr=+sme2` and `FileCheck` to verify exact diagnostics.
- Covered failures: bad vector-list size, bad alignment/multiplicity for two-register lists, mismatched element widths between destination and source lists, and invalid suffix combinations.
- Dependencies/integration: tied to AArch64 assembler diagnostics text; it validates operand-class checking rather than encoding.
- Risks: exact message text is part of the contract here, so diagnostic wording changes will break the test; coverage is narrow and focused on list validation.
- Study notes: shows the assembler distinguishes generic `invalid operand for instruction` from richer list-shape errors like “expected list with 2 consecutive SVE vectors...”.
