# Research: sources/llvm-project/llvm/utils/rsp_bisect.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/rsp_bisect.py`
- Purpose: bisects path entries inside an `.rsp` file to find the first object/library whose version from an alternate build directory changes test behavior.
- Key symbols/config: `modify_rsp()` rewrites path-bearing entries after a threshold by prefixing `--other-rel-path`; `test_modified_rsp()` writes a temporary mutated rsp and runs the supplied test binary; `bisect()` performs the binary search over file positions.
- Dependencies / risks / study notes: assumes path-like entries are identified solely by containing `/`, so Windows-style paths are unsupported; the test is run as a single executable path with no args; the original rsp contents are restored in a `finally` block, which is important for reruns.
