# Research: sources/mold/src/linker-script.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/linker-script.cc`

- Purpose: implements a deliberately small linker-script parser, mainly for GNU-style `INPUT`/`GROUP` wrapper scripts such as distro `libc.so` text files, plus version-script and dynamic-list parsing.
- Important symbols/configuration:
  - `Script<E>::tokenize()` handles whitespace, `/* ... */`, `#` comments, quoted strings, and bare tokens.
  - `resolve_path()` supports sysroot-prefixed absolute paths, `=path`, `-lfoo`, relative-to-script lookup, and library search paths; optionally rejects incompatible targets via `get_machine_type()`.
  - `parse_linker_script()` accepts `OUTPUT_FORMAT`, `INPUT`, `GROUP`, `VERSION`, simple `a = b;` defs, and semicolons.
  - version-script helpers populate `ctx.arg.version_definitions`, `ctx.version_patterns`, `ctx.default_version`, and `ctx.arg.defsyms`.
  - `parse_dynamic_list()` reuses the same tokenizer for dynamic-list syntax.
- Dependencies: `mold.h`, filesystem utilities, `get_machine_type`, `read_file`, and `ReaderContext`.
- Integration role: lets normal input-reading treat certain text files as dependency-expanding scripts instead of binaries.
- Risks:
  - parser scope is intentionally narrow and will reject broader GNU ld script syntax;
  - tokenizer does not show escape-sequence handling for quoted strings;
  - target inference in `get_script_output_type()` is hardcoded to a few formats.
- Study notes: diagnostics are fairly user-friendly, with line/column caret reporting from `error()`.
