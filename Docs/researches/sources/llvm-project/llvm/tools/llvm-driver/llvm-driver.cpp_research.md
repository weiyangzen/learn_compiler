# Research: sources/llvm-project/llvm/tools/llvm-driver/llvm-driver.cpp

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-driver/llvm-driver.cpp`
Implements the unified `llvm` driver runtime. Important symbols are the generated declarations from `LLVMDriverTools.def`, compile-time `subcommands` help text, `printHelpMessage()`, and `findTool()`, which matches argv[0] or subcommand names/aliases case-insensitively with suffix rules, constructs a `ToolContext`, and recurses when invoked as plain `llvm`. Dependencies are `LLVMDriver.h`, command-line/init support, path utilities, and the generated tool table; integration role is dispatch to tool-specific `*_main` entrypoints. Risks/study notes: name matching is permissive (`rfind_insensitive` with delimiter check), which supports alias binaries but makes matching rules worth auditing when adding similarly named tools.
