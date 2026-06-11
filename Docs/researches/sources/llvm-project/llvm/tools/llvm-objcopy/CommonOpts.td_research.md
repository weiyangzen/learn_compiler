# Research: sources/llvm-project/llvm/tools/llvm-objcopy/CommonOpts.td

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objcopy/CommonOpts.td`
Shared option vocabulary for `llvm-objcopy` and `llvm-strip`, plus Mach-O/COFF option groups. The `Eq` multiclass standardizes `--foo value` and `--foo=value` spellings, while many core strip/remove/keep/archive/date options are centralized here (`strip_all`, `strip_debug`, `remove_section`, `keep_symbol`, `wildcard`, `regex`, etc.). It integrates as a reusable schema layer included by `ObjcopyOpts.td` and `StripOpts.td`, keeping aliases/help consistent across personalities. Study note: help text already encodes format-specific semantics, so parser code should stay aligned with these promises.
