# Research: sources/llvm-project/llvm/test/TableGen/dag-isel-subregs.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/dag-isel-subregs.td`
DAG-isel test for subregister indices emitted from subreg-composed patterns. `EXTRACT_SUBREG` patterns for low and high subvectors verify emitted integer IDs for `sub0_sub1` and `sub30_sub31`, including large encoded values. It ties selector generation to register-subreg metadata.
