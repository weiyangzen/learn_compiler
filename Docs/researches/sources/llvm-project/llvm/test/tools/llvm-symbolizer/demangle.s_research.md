# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/demangle.s

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/demangle.s`
Purpose: Tests demangling option behavior in `llvm-symbolizer` and `llvm-addr2line`.

Important symbols/configuration: Defines mangled function `_Z1cv`; RUN lines cover `--demangle`, `--no-demangle`, `-C`, and pprof-style `-demangle=false/true`.

Dependencies: `llvm-mc`, `llvm-symbolizer`, `llvm-addr2line`, `FileCheck`.

Integration role: CLI precedence/compatibility test for demangling flags.

Risks: Assumes Itanium demangler yields `c()`.

Study notes: “last flag wins” is the core semantic being checked.
