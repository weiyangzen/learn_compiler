# Research: sources/llvm-project/llvm/test/tools/llvm-ctxprof-util/Inputs/invalid-flat.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ctxprof-util/Inputs/invalid-flat.yaml`
- Purpose/role: Invalid flat-profile schema fixture.
- Key content: Contains `FlatProfiles` entries with only `Guid`; no `Counters`.
- Risks/study notes: Isolates required-field validation inside flat profiles.
