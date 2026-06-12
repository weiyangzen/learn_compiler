# Research: sources/llvm-project/mlir/lib/Query/QueryParser.cpp

## Purpose
Implements the command parser and completion engine for mlir-query command lines.

## Important APIs/data structures
`QueryParser::lexWord` tokenizes command words while preserving newlines. `LexOrCompleteWord<T>` combines `StringSwitch` parsing with line-editor completions. `ParsedQueryKind` enumerates supported commands. `completeMatcherExpression` delegates matcher-expression completions to the matcher parser.

## Control Flow
`doParse` lexes the first command and dispatches to comment/no-op skipping, `HelpQuery`, `QuitQuery`, or matcher parsing. Match parsing trims the matcher source, calls `matcher::internal::Parser::parseMatcherExpression`, constructs a `MatchQuery`, and leaves unconsumed matcher text as `remainingContent`. `endQuery` rejects unexpected trailing words but permits comments and newline-separated remaining content.

## Dependencies
Depends on `QueryParser.h`, LLVM `StringSwitch`, query classes, matcher diagnostics, matcher parser, `QuerySession` registry data, and named values.

## Integration Points
Called by public `mlir::query::parse` and `complete`. It is also the bridge between shell-like command parsing and the matcher expression parser.

## Risks
Completion logic depends on raw pointer offsets into `StringRef` storage; callers must pass positions for the exact same line buffer. Comment/newline recursion must preserve `remainingContent` correctly for multi-command sessions.

## Test/build signals
Parser tests should cover abbreviations (`m`, `q`), comments, trailing input, matcher diagnostics, and command/matcher completions.
