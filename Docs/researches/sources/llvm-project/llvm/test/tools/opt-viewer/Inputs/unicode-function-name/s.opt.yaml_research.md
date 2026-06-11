# Research: sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/unicode-function-name/s.opt.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/unicode-function-name/s.opt.yaml`
Purpose: verifies remark parsing/rendering when callee names contain Unicode (`•`). Important record: one `sil-inliner` `Passed` remark at `s.swift:12:16`. Integration role: regression for Unicode-safe parsing, HTML generation, and hyperlink text. Risk/study note: even a single record is enough because the failure mode is usually encoding/escaping.
