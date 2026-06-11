# Research: sources/llvm-project/llvm/tools/llvm-cxxfilt/Opts.td

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cxxfilt/Opts.td`
Defines the command-line grammar for `llvm-cxxfilt`. Important options are `--quote`, `--strip-underscore`/`--no-strip-underscore`, `--types`, `--no-params`, `--version`, and `--format` (documented as ignored except for GNU support), with short-option aliases and grouped-short support. Dependencies are LLVM’s `OptParser.td`; integration role is generated parser input. Risk/study notes: format selection is accepted but intentionally not honored beyond GNU, which is a compatibility caveat.
