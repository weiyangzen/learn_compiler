# Research: sources/llvm-project/llvm/tools/llvm-remarkutil/RemarkUtilHelpers.h

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-remarkutil/RemarkUtilHelpers.h`
- Shared header for remarkutil subcommands. It defines the CLI-option macros used throughout the tool (`INPUT_FORMAT_COMMAND_LINE_OPTIONS`, `REMARK_FILTER_COMMAND_LINE_OPTIONS`, etc.), declarations for helper functions, `FilterMatcher`, `Filters`, and `RemarkBuilder`.
- `RemarkBuilder` is notable ABI/tooling-wise because it constructs synthetic `Remark` objects with allocator-backed interned strings, mirroring diagnostic-style emission. Study note: this header is the source of cross-subcommand CLI consistency and of the filter setup macro that composes multiple optional matchers.
