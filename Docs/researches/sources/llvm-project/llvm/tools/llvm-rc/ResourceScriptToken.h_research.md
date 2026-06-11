# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptToken.h

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptToken.h`
- Declares `RCToken` and the exported `tokenizeRC` API.
- `RCToken::Kind` is generated from `ResourceScriptTokenList.def`, keeping token enumeration centralized between lexer and parser.
- `RCToken` stores only `StringRef` slices into the original input; `intValue()` reparses the token text on demand and `isLongInt()` inspects a trailing `L`.
- Helper predicates `isLowPrecedenceBinaryOp()` and `isHighPrecedenceBinaryOp()` are part of parser support, not generic token functionality.
- Integration role: shared lexical ABI between preprocessing/tokenization and AST parsing.
- Risks/study notes: token objects do not own memory, so the source buffer must remain alive while tokens/AST `StringRef`s are in use.
