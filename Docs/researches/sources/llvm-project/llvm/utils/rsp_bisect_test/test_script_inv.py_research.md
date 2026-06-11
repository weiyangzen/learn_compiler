# Research: sources/llvm-project/llvm/utils/rsp_bisect_test/test_script_inv.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/rsp_bisect_test/test_script_inv.py`
- Purpose: inverse-polarity companion to `test_script.py`, used to confirm the bisector works regardless of whether success corresponds to exit `0` or exit `1`.
- Key symbols/config: same `rsp` read path and token check, but exits `1` when the token is present and `0` otherwise.
- Dependencies / risks / study notes: same minimal fixture role; verifies the bisector only needs differing outcomes, not a fixed “pass means zero” convention.
