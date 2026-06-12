# Research: sources/nasm/asm/labels.c

## Purpose
`labels.c` manages NASM labels and symbols: lookup, declaration, definition, local-label scoping, mangling, backend/debug symbol emission, phase-change tracking, and lifetime storage.

## Important APIs/Data Structures
- `lookup_label()` returns label type plus segment/offset for defined labels.
- `declare_label()` records symbol class and optional special attributes.
- `define_label()` assigns segment/offset/size and emits symbol definitions when appropriate.
- `backend_label()` defines backend-owned labels.
- `init_labels()` and `cleanup_labels()` manage label-table lifetime.
- `set_label_mangle()` configures global/local prefixes and suffixes.
- `local_scope()` returns the current non-local label base for local labels.
- `union label` stores symbol definition fields or block-admin fields.
- `struct permts` is permanent string storage for labels, mangled names, and attributes.
- `global_offset_changed` counts symbol changes that may require another pass.

## Control Flow
`init_labels()` allocates the first label block and permanent string block, initializes the previous-label scope to empty, and marks the module initialized. `find_label()` resolves local labels against `prevlabel`, looks in the hash table, and optionally allocates a new `union label` from block storage.

`declare_label()` delegates to `declare_label_lptr()`, which handles compatible redeclarations, extern/required/global/common promotion rules, special attribute consistency, and conflicting type errors. `define_label()` creates or finds the label, assigns pseudo-segments for extern/common-like symbols, handles backend `herelabel()` remapping, updates local-label base scope, handles common sizes, detects redefinitions and phase changes, updates definition source location, and calls `out_symdef()` for first definitions in a pass.

`out_symdef()` decides when to call `ofmt->symdef()` and `dfmt->debug_deflabel()`, including final-pass special fixups and extern-to-required promotion based on references.

## Dependencies
The module includes `nasm.h`, `nasmlib.h`, `error.h`, `hashtbl.h`, and `labels.h`. It uses global pass state, `location`, output/debug callbacks (`ofmt`, `dfmt`), source location helpers, segment allocation/switching, TASM compatibility mode, and directive enums for mangling setup.

## Integration Points
- Expression evaluation calls `lookup_label()` and `local_scope()`.
- Directive handling calls `declare_label()`, `define_label()`, and `set_label_mangle()`.
- Code generation and parsers call `define_label()` for normal labels and `EQU`.
- Output formats receive symbol definitions through `ofmt->symdef()` and optional `ofmt->herelabel()`.
- Debug formats receive non-special symbol definitions through `dfmt->debug_deflabel()`.
- Pass control observes `global_offset_changed` to detect phase convergence.

## Risks
Label behavior is pass-dependent and can affect convergence. Local labels are resolved by string concatenation with `prevlabel`, so scope updates must exclude local and special labels correctly. Redeclaration rules for extern/global/common/required symbols are nuanced and backend-sensitive. Permanent string storage is freed only at cleanup, which is intentional but unsuitable for mid-run reclamation. `global_offset_changed` increments on any segment/size/offset change, so false changes can force extra passes and missed changes can produce wrong code. Backend `herelabel()` can switch segments and alter offsets during definition.

## Test/Build Signals
Tests should cover normal labels, dot-local labels, TASM `@@` locals, NASM `..` special labels, repeated identical and conflicting definitions, phase changes across passes, extern/global/common/required declaration orderings, special attribute consistency, label mangling directives, backend labels, output/debug symbol callbacks, `EQU`, common sizes, and cleanup/reinitialization.
