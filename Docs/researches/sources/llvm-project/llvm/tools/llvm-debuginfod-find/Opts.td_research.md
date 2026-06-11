# Research: sources/llvm-project/llvm/tools/llvm-debuginfod-find/Opts.td

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-debuginfod-find/Opts.td`
Declarative CLI for the debuginfod fetch client. Important options are mutually exclusive artifact selectors `--executable`, `--debuginfo`, and `--source`, plus `--dump` and repeatable `--debug-file-directory`. Dependencies are standard LLVM option DSL constructs; integration role is to generate parser tables for the client. Study note: exclusivity is enforced in code, not in the tablegen schema.
