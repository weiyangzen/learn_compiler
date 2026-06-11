# Research: sources/llvm-project/llvm/test/tools/llvm-ctxprof-util/Inputs/bad.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ctxprof-util/Inputs/bad.yaml`
- Purpose/role: Malformed YAML input fixture for negative parser coverage.
- Key content: A single list item `- f`; it does not match any expected context-profile schema.
- Risks/study notes: Useful baseline for “syntactically YAML, semantically wrong” handling.
