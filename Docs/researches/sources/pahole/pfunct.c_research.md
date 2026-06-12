# Research: sources/pahole/pfunct.c

## Purpose
`pfunct.c` implements the `pfunct` command for inspecting function debug information. It can list unique functions, print prototypes, show statistics such as size/parameter count/inline expansions/local variables, locate functions by address, query ELF symbol tables, and emit compilable function stubs with dependent type definitions.

## Important APIs/Data Structures
The central local structure is `struct fn_stats`, which stores a function tag, source CU, inline-expansion totals, definition count, and whether it was already printed. A global `fn_stats__list` deduplicates functions across CUs by name. The command uses `struct conf_fprintf`, `struct conf_load`, `struct languages`, and `struct type_emissions`. Important functions include `function__filter()`, `cu_unique_iterator()`, `function__show()`, `function__emit_type_definitions()`, `pfunct_stealer()`, and `elf_symtab__show()`.

## Control Flow
`main()` parses argp options, initializes language filtering, optionally handles `--symtab` without loading debug info, initializes dwarves, loads files, and then either prints a requested function/class/address or accumulated statistics. For targeted `-f`, `-c`, or `--all` modes, `conf_load.steal` is set to `pfunct_stealer()` so matching CUs can be processed during load and deleted early. Otherwise `cus__for_each_cu()` gathers unique functions with `cu_unique_iterator()` and a selected formatter prints the result.

## Dependencies
The file depends on `dwarves.h`, `dwarves_emit.h`, `dutil.h`, and `elf_symtab.h`, plus POSIX file APIs and libelf/GElf APIs reached through symbol-table helpers. It also depends on DWARF inline-state constants and list helpers from the dwarves infrastructure.

## Integration Points
`pfunct` is used by several listed tests to compare DWARF and BTF function prototypes, including `btf_functions.sh`, `gcc_true_signatures.sh`, and `pfunct-btf-decl-tags.sh`. Its `--format_path=btf` path validates BTF loader function output, while `--format_path=dwarf` validates source DWARF. `--no_parm_names`, `--compile`, and `--all` are important compatibility surfaces for those tests.

## Risks
Function deduplication is name-based, so static functions with the same name can be collapsed unless `--all` is used. BTF and DWARF paths differ: BTF mode bypasses some filtering by treating every CU function as addable. The compilable-output path guesses return stubs and follows pointer/modifier chains, so unusual return types may need more cases. The displayed source has a duplicated `else if (tag__is_type(...))` line in `function__emit_type_definitions()`, which looks like an accidental repeated branch.

## Test/Build Signals
Useful checks are `pfunct -P FILE`, `pfunct --all --no_parm_names -F dwarf FILE`, `pfunct --all -F btf FILE`, and `pfunct --symtab FILE`. The BTF-focused shell tests exercise prototype comparison, decl-tag printing, and optimized true-signature behavior.
