# Research: sources/llvm-project/llvm/test/Analysis/Lint/lit.local.cfg

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/Analysis/Lint/lit.local.cfg`
- Purpose: restricts Lint analysis tests to LLVM IR files.
- Key symbols/config: `config.suffixes = [".ll"]`.
- Dependencies/integration: lit local config.
- Risks/study notes: avoids accidental treatment of helpers as tests.
