# Research: sources/llvm-project/llvm/tools/llvm-nm/Opts.td

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-nm/Opts.td`
- Purpose: declarative option schema for `llvm-nm`, including generic GNU-like flags plus Mach-O/XCOFF-specific extensions and many aliases.
- Important symbols/config: helper multiclasses `BB` and `Eq` generate paired `--foo` / `--no-foo` and `--name=` / `--name value` forms; core options cover demangling, format, sorting, filtering, radices, line numbers, dynamic/debug/special symbols, and filename/size printing; Mach-O group adds dyldinfo, arch, section, and hex-dump options; XCOFF group adds `--no-rsrc`.
- Dependencies: `llvm/Option/OptParser.td`.
- Integration role: feeds generated parser tables for the `llvm-nm` driver.
- Risks: many aliases overlap traditional Unix nm spellings; precedence and interaction are determined later in the driver, not here. `without_aliases` is hidden, so it is part of the API surface but not normal help output.
- Study notes: this file is the quickest way to see which object-format-specific behaviors `llvm-nm` exposes at the CLI boundary, even without the implementation source.
