# Research: sources/llvm-project/llvm/tools/llvm-yaml-parser-fuzzer/yaml-parser-fuzzer.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-yaml-parser-fuzzer/yaml-parser-fuzzer.cpp`
Purpose: fuzzes `llvm::yaml::Stream` for crash resistance and one-past-end stability.

Important symbols/configuration:
- `isValidYaml` constructs `yaml::Stream` over a `StringRef` and calls `validate()`.
- The fuzz entry tests four related byte presentations: raw input, NUL-stripped input, NUL-terminated input, and input with a nonzero byte one-past-the-end.
- Traps if parser validity differs across representations that expose the same logical byte span.

Dependencies/integration:
- Uses `YAMLParser.h` and `SourceMgr`.

Risks:
- The invariant specifically targets accidental reads past the declared buffer end.
- `Input.shrink_to_fit()` attempts to reduce spare capacity, strengthening the boundary test, but allocator behavior is still implementation-defined.

Study notes:
- This is a well-focused parser-boundary fuzzer rather than a semantic YAML validator.
