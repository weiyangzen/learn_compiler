# Research: sources/llvm-project/llvm/utils/lit/lit/ShUtil.py

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/ShUtil.py`
Implements shell lexing/parsing through `ShLexer` and `ShParser`, producing `ShCommands` AST nodes with support for quoting, globs, redirects, and simple command sequencing. Role is lit’s shell parser. Risk/study: it deliberately omits full shell precedence/semantics (`FIXME: Operator precedence!!`), so behavior is intentionally shell-like, not shell-complete.
