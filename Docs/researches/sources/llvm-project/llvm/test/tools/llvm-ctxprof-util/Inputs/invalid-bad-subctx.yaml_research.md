# Research: sources/llvm-project/llvm/test/tools/llvm-ctxprof-util/Inputs/invalid-bad-subctx.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ctxprof-util/Inputs/invalid-bad-subctx.yaml`
- Purpose/role: Negative fixture for malformed nested callsite/context structure.
- Key content: Starts a `Contexts` entry with `Guid` and `Counters`, but `Callsites` is malformed inline YAML (`Callsites: - Guid: 1`).
- Risks/study notes: Targets parser robustness at nested sequence/object boundaries, not missing top-level sections.
