# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptParser.h

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptParser.h`
- Declares `RCParser`, its token cursor model (`Tokens`, `CurLoc`, `End`), and the public entrypoint `parseSingleResource()`.
- The header lays out the parser architecture cleanly: token readers (`readInt`, `readString`, `readTypeOrName`), expression parsers, optional-statement parsing, per-resource parsing, and `VERSIONINFO` helpers.
- `ParserError` is the parser-specific `llvm::ErrorInfo` type; it precomputes a human-readable message and maps failures to `std::errc::invalid_argument`.
- `OptStmtType` encodes grammar variants for ordinary resources vs `DIALOG` vs `DIALOGEX`, which controls which optional statements are accepted.
- `StringSaver Saver{Alloc}` is important configuration: the parser interns synthesized strings such as concatenated filenames and needs allocator-backed stable storage.
- Integration role: this file is the contract between tokenization and resource AST construction; downstream code only needs the parser interface and AST headers.
- Risks/study notes: returned AST nodes often contain `StringRef` slices into token storage or `Saver` storage, so parser/input lifetime must outlive consumers. `ParserError` stores iterators in addition to text, but visible code only exposes the formatted message.
