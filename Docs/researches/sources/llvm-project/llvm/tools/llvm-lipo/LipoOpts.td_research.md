# Research: sources/llvm-project/llvm/tools/llvm-lipo/LipoOpts.td

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-lipo/LipoOpts.td`
- Purpose: declarative option schema for `llvm-lipo`.
- Important symbols/config: action-group options `verify_arch`, `archs`, `info`, `thin`, `extract`, `remove`, `create`, `replace`; non-action options `arch`, `segalign`, `output`, `fat64`, `version`, `help`.
- Dependencies: `llvm/Option/OptParser.td` and LLVM tablegen option parser generation.
- Integration role: drives numeric option IDs, spelling tables, help text, and parsing behavior consumed in `llvm-lipo.cpp`.
- Risks: `verify_arch` uses `KIND_REMAINING_ARGS`, so its parsing semantics differ from ordinary fixed-arity options; CLI invariants are enforced in C++, not here.
- Study notes: `segalign` and `arch` are both `MultiArg`; action exclusivity is only partially encoded here and completed in runtime validation.
