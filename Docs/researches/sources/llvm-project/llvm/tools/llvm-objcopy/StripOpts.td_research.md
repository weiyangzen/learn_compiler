# Research: sources/llvm-project/llvm/tools/llvm-objcopy/StripOpts.td

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objcopy/StripOpts.td`
Small strip-specific extension over `CommonOpts.td`. It adds output selection, aliases like `-s`, `-d`, `-S`, an explicit `--no-strip-all`, and Mach-O `-T`/`strip_swift_symbols`. Integration is through `StripOpts.inc` into `parseStripOptions`, which merges these with common strip/remove/keep semantics. Risk/study note: because `llvm-strip` defaults to strip-all behavior unless countermanded in parser logic, this schema alone does not describe final behavior.
