# Research: sources/llvm-project/llvm/test/TableGen/nested_ifdef_main.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/nested_ifdef_main.td`
Purpose: top-level integration test for the two nested-ifdef include fragments. It includes both `.inc` files and checks presence of `bar`, `foo`, `haha`, and local `zoo`; integration is end-to-end preprocessor/include handling under `-I %p`. Risks/study notes: verifies that including the guarded file both directly and transitively does not suppress valid definitions or duplicate them.
