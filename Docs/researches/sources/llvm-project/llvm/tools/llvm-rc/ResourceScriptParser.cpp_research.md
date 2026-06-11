# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptParser.cpp

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptParser.cpp`
- Implements `llvm::rc::RCParser`, turning a token stream into typed `RCResource`/`OptionalStmt` objects with LLVM `Expected`/`Error` propagation via local `RETURN_IF_ERROR` and `ASSIGN_OR_RETURN`.
- Top-level dispatch is `parseSingleResource()`: it handles unnamed `LANGUAGE`/`STRINGTABLE`, otherwise reads `name` + `type` and routes to resource-specific parsers such as `parseDialogResource`, `parseMenuResource`, `parseVersionInfoResource`, or `parseUserDefinedResource`.
- Integer expression parsing is a notable subsystem: `parseIntExpr1/2/3` implement RC arithmetic and the special `not` mask behavior via `IntWithNotMask`; precedence intentionally differs from C for `+ - & |`, matching RC semantics described in comments.
- Resource-specific parsing covers RC grammar details: memory flags (`parseMemoryFlags`), optional statements before blocks, control decoding for `DIALOG/DIALOGEX`, recursive menu parsing, `VERSIONINFO` fixed fields plus nested `BLOCK`/`VALUE`, and file-vs-inline user-defined resources.
- String/filename handling depends on token text, not normalized AST strings. `readFilename()` concatenates adjacent quoted string tokens and preserves a leading `L` marker using `StringSaver`.
- Integration role: this is the central grammar layer between tokenization (`RCToken`) and downstream consumers/visitors such as the resource writer.
- Risks: `readInt()` drops the `not` mask by returning only `RCInt`; callers that need exclusion semantics must use `parseIntExpr1()` directly. `parseStyleStmt()`/`parseExStyleStmt()` use `readInt()` rather than the richer mask-aware path. `readIntsWithCommas()` intentionally enforces commas more strictly than historical `rc.exe`. Most returned `StringRef`s are backed by the original token buffer or the parser’s `StringSaver`, so lifetime assumptions matter.
