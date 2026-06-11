# Research: sources/llvm-project/llvm/tools/llvm-symbolizer/Opts.td

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-symbolizer/Opts.td`
- Declarative option set for symbolization, including build-id/object selection, inline handling, output styles, debuginfod, GSYM, Mach-O dSYM hints, markup filtering, and many GNU/asan/pprof compatibility aliases.
- Study note: dual-form boolean options (`--foo` / `--no-foo`) and `addr2line` aliases are central to how the binary adapts behavior by invocation name.
