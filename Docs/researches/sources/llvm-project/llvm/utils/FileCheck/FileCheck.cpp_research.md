# Research: sources/llvm-project/llvm/utils/FileCheck/FileCheck.cpp

Source group: `group-007273-61e102f40701`
Grouped report: `Docs/researches/groups/group-007273-61e102f40701_research.md`

## `sources/llvm-project/llvm/utils/FileCheck/FileCheck.cpp`
- Purpose: CLI front-end for `llvm::FileCheck`. It parses command-line and `FILECHECK_OPTS`, loads the check/input files, runs matching, and optionally emits richly annotated input dumps for failures or debugging.
- Important symbols/configuration: many `cl::opt`/`cl::list` flags populate `FileCheckRequest` fields such as `CheckPrefixes`, `CommentPrefixes`, `ImplicitCheckNot`, `GlobalDefines`, `AllowEmptyInput`, `MatchFullLines`, `EnableVarScope`, `IgnoreCase`, and dump-related enums `DumpInputValue` / `DumpInputFilterValue`. `VerboseVerbose` forces `Req.Verbose = true`.
- Diagnostic/dump pipeline: `MarkerStyle`, `getMarker`, `InputAnnotation`, `InputAnnotationLabeler`, `MarkerRange`, `buildInputAnnotations`, and `DumpAnnotatedInput` convert `FileCheckDiagList` into line/column markers, labels like `check:12` / `dag:imp1`, context elision, and colorized annotations. This is the visible implementation complexity in the file.
- Dependencies/integration: depends on `llvm/FileCheck/FileCheck.h` for matching semantics and diagnostics, `SourceMgr`/`MemoryBuffer` for source locations, and `WithColor`/`raw_ostream` for rendering. `main()` canonically normalizes both files via `FC.CanonicalizeFile`, registers them in `SourceMgr`, and passes the same manager to `readCheckFile` and `checkInput`.
- Risks/study notes: dump behavior has subtle precedence rules driven by enum ordering and `max_element`; annotation ordering is intentionally by input line then diagnostic creation order, not column order. `MatchNoteDiag` without a range is artificially anchored to a truncated result/search range, which matters when studying why notes appear where they do. Exit codes are semantically important: `2` for operational/config errors, `1` for mismatch, `0` for success.
