# Research: sources/pahole/ctracer.c

## Purpose
`ctracer.c` implements a source generator for tracing methods that operate on a target struct. It loads debug info, finds functions with parameters pointing to the target struct or related aliases/pointer-holder structs, and emits SystemTap probes plus C helper/header files for collecting a reduced "mini" class state.

## Important APIs/Data Structures
- CLI options: `--src_dir/-d`, `--cu_blacklist/-C`, `--dir/-D`, `--glob/-g`, and `--recursive/-r`; positional args are `FILE CLASS`.
- Global state includes `class_name`, `methods_cus`, `mini_class`, output file handles, `init_blacklist`, `emissions`, `cu_blacklist`, and `probes_emitted`.
- `struct structure` pairs a class tag with the CU where it was found; `aliases` holds first-member embedding aliases, and `pointers` holds structs with members pointing to the target type.
- Key discovery functions: `cu_find_methods_iterator`, `class__find_aliases`, `class__find_pointers`, `pointer_filter`, and `alias_filter`.
- Key emitters: `class__emit_classes`, `class__emit_class_state_collector`, `class__emit_ostra_converter`, `function__emit_probes`, and `cu_emit_functions_table`.

## Control Flow
`main` initializes dwarves, parses options, optionally loads a directory of object files, loads the positional file, builds an init-section blacklist from ELF symbols, verifies the target struct exists, opens generated output files, emits SystemTap prelude code, discovers aliases and pointer-holder structs, emits class definitions and a mini-class collector, emits an ostra converter, loads CU blacklist entries, finds methods for the target, aliases, and pointer-holder structs, emits entry/return probes, writes the function table, closes files, and exits. Method discovery filters out inlined/abstract functions, duplicate tool nodes, functions without a parameter of the target type, and functions blacklisted from `.init.text`.

## Dependencies
The file depends on argp, libelf/GElf, POSIX file APIs, tree search APIs, project headers `dwarves_reorganize.h`, `dwarves_emit.h`, `dwarves.h`, `dutil.h`, and `elf_symtab.h`. It relies on many internal type/model emitters and class-reorganization helpers.

## Integration Points
`ctracer` consumes the generic CU loading layer (`cus__load_file`, `cus__load_dir`), ELF section/symtab helpers from `dutil.c` and `elf_symtab`, and type-emission helpers to generate C declarations. Its generated artifacts include `<class>.functions`, `ctracer_methods.stp`, `ctracer_collector.c`, `ctracer_classes.h`, `<class>.fields`, and `ctracer2ostra.c`.

## Risks
- Generated SystemTap prelude contains an absolute include path (`/home/acme/git/pahole/lib/ctracer_relay.h`), making output environment-specific.
- Output file paths are built with fixed buffers and unvalidated class/source-directory names.
- Probe de-duplication by bare function name can skip distinct static functions with the same name in different CUs; a comment notes this limitation.
- Class alias detection is recursive and name-based; complex embedding patterns can cause missed or duplicated relationships.
- Generated C directly references struct members, so bitfields, unsupported member types, or renamed/private members can break compilation.

## Test/Build Signals
Build requires argp, libelf, and the internal dwarves emit/reorganize code. Runtime signals include successful object/CU loading, target struct discovery, generated output files in `src_dir`, a populated `<class>.functions` table, and compilable `ctracer_collector.c`/`ctracer2ostra.c`. Tests should cover direct target methods, alias methods, pointer-holder methods, CU blacklist behavior, and `.init.text` blacklist filtering.
