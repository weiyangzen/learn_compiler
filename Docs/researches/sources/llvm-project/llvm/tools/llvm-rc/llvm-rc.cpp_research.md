# Research: sources/llvm-project/llvm/tools/llvm-rc/llvm-rc.cpp

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/llvm-rc.cpp`
- Main driver for `llvm-rc` and windres-compatible invocation. It covers CLI parsing, preprocessing, tokenization, parsing, resource writing, and `.res` to COFF conversion.
- There are two generated option-table stacks: normal `llvm-rc` options (`Opts.inc`) and GNU-compatible `windres` options (`WindresOpts.inc`). `isWindres()` selects mode from the executable name.
- `RcOptions` is the central runtime configuration object: preprocessing flags, target triple, input/output formats, include/codepage/language settings, dry-run/verbose mode, and writer parameters.
- `preprocess()` shells out to clang or a user-specified preprocessor, forwarding include/define options and optionally printing the exact command for `###`.
- `doRc()` is the RC compilation pipeline: preprocess if enabled, load file, `filterCppOutput`, `tokenizeRC`, optionally dump tokens, initialize `ResourceFileWriter`, emit an initial `NullResource` and default `LanguageResource`, parse resources one-by-one with `RCParser`, and finally flush deferred string tables.
- `doCvtres()` handles `.res -> .obj/.o` conversion using `object::WindowsResourceParser` and `writeWindowsResourceCOFF`, with explicit machine-type mapping from the selected target triple.
- Integration role: orchestration entrypoint tying together parser/AST/writer/object-library pieces; also the source of GNU windres compatibility behavior.
- Risks: preprocessing depends on external tool discovery and temp files. Only code pages `0`, `1252`, and `65001` are accepted. Some compatibility behavior is intentionally approximate, especially shell-style unescaping and input/output defaults. The pipeline assumes `filterCppOutput` and parser semantics are sufficient after preprocessing.
