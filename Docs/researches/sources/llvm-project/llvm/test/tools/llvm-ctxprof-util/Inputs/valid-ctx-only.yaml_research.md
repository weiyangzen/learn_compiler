# Research: sources/llvm-project/llvm/test/tools/llvm-ctxprof-util/Inputs/valid-ctx-only.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ctxprof-util/Inputs/valid-ctx-only.yaml`
- Purpose/role: Positive fixture containing only hierarchical `Contexts`.
- Key content: Two root contexts with `Guid`, `TotalRootEntryCount`, `Counters`, and nested `Callsites`; includes large unsigned values near `2^64`.
- Risks/study notes: Useful for testing unsigned GUID handling and nested callsite arrays without any flat-profile section.
