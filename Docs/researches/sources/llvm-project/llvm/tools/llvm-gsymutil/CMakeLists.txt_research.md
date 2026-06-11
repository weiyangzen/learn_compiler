# Research: sources/llvm-project/llvm/tools/llvm-gsymutil/CMakeLists.txt

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-gsymutil/CMakeLists.txt`
- Purpose: build script for `llvm-gsymutil`, including option-table generation.
- Important configuration: links debug-info, MC/object, support, target-parser, and all enabled targets; generates `Opts.inc` from `Opts.td` via `-gen-opt-parser-defs`; enables `GENERATE_DRIVER`.
- Dependencies: `GSYMUtilOptsTableGen`.
- Integration role: wires the GSYM utility’s custom option parser and multi-architecture object/debug-info dependencies.
- Study notes: `${LLVM_TARGETS_TO_BUILD}` linkage indicates this tool may need broad target knowledge for object handling.
