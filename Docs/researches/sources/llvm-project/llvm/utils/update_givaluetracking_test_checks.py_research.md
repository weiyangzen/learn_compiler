# Research: sources/llvm-project/llvm/utils/update_givaluetracking_test_checks.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/update_givaluetracking_test_checks.py`
- Purpose: regenerates MIR FileCheck assertions for GlobalISel KnownBits/SignBits analysis output.
- Key symbols/config: `VT_FUNCTION_RE` matches per-function value-tracking dumps; RUN lines must invoke `llc`; `.mir` inputs automatically gain `-x mir`; `mir.add_mir_checks()` writes the final check blocks.
- Dependencies / risks / study notes: depends on `llc`, `UpdateTestChecks.common`, and `UpdateTestChecks.mir`; extraction is format-sensitive because it keys off textual `KnownBits:` and `SignBits:` lines; narrower than the generic MIR updater, but specialized for this analysis pass.
