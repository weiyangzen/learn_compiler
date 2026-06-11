# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-wide-chars.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-wide-chars.s`
Purpose: checks `--debug-vars --source` alignment when source lines and variable names contain East Asian wide characters. Symbols are `foo`, source file substitution via `sed`, DWARF4 location data for variable `喵`, and the `UNSUPPORTED: system-windows` guard because console rendering differs. Integration role is output-width handling rather than DWARF semantics; risk is platform/terminal width behavior and UTF-8 display assumptions. Study note: useful for tracing objdump’s printable-width logic, not just disassembly.
