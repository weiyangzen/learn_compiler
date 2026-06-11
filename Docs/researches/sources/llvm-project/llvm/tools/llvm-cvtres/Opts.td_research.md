# Research: sources/llvm-project/llvm/tools/llvm-cvtres/Opts.td

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cvtres/Opts.td`
Declarative CLI spec for `llvm-cvtres`, compatible with both `/` and `-` prefixes. Important options include `MACHINE`, `OUT`, `VERBOSE`, `HELP`, and LLVM-specific `TIMESTAMP`; several Microsoft-compatible switches are present but explicitly “Not implemented”. Dependencies are the LLVM option-table generator DSL from `OptParser.td`; integration role is to generate `Opts.inc` consumed by `llvm-cvtres.cpp`. Risk/study notes: presence of stubbed options implies compatibility-first parsing without full behavior parity.
