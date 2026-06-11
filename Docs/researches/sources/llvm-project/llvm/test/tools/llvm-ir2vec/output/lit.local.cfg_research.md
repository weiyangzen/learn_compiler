# Research: sources/llvm-project/llvm/test/tools/llvm-ir2vec/output/lit.local.cfg

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ir2vec/output/lit.local.cfg`
Purpose: marks the `output` directory as data-only by setting `config.suffixes = []`. Integration role: keeps reference artifacts from being collected as tests. Risk/study note: simple but important; without it, helper files could become spurious test cases.
