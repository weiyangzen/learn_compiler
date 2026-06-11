# Research: sources/llvm-project/llvm/tools/llvm-objdump/ObjdumpOpts.td

Source group: `group-007208-f82e7f1a6b0c`
Grouped report: `Docs/researches/groups/group-007208-f82e7f1a6b0c_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/ObjdumpOpts.td`
- Purpose: TableGen specification for `llvm-objdump` CLI options, aliases, help text, grouped Mach-O flags, and value constraints.
- Important configuration: general dump controls (`--disassemble`, `--reloc`, `--syms`, `--section`, `--source`, `--line-numbers`), debug/source rendering (`--debug-vars`, `--debug-inlined-funcs`, `--debug-indent`), offloading (`--offloading`), build-id/debuginfod lookup, target selection (`--arch-name`, `--triple`, `--mcpu`, `--mattr`), and Mach-O options in `grp_mach_o`.
- Reusable TableGen helpers: `multiclass B` builds `--foo` / `--no-foo` pairs; `multiclass Eq` supports `--name value` and `--name=value`.
- Dependencies: `llvm/Option/OptParser.td`; generates `ObjdumpOpts.inc`, which feeds both the string tables and option metadata in `llvm-objdump.cpp`.
- Integration role: directly determines accepted spelling, aliases, hidden flags, metavar/help text, and value validation hooks visible in `parseObjdumpOptions`.
- Risks: semantics are sometimes only documented in help text, not enforced here; some implications are implemented in C++ afterward (`--source` implies disassembly, `--pretty-pgo-analysis-map` depends on `--symbolize-operands`).
- Study notes: read this alongside `parseObjdumpOptions`; `.td` defines syntax, C++ defines behavior.
