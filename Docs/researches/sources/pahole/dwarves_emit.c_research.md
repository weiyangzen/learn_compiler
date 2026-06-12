# Research: sources/pahole/dwarves_emit.c

## Purpose

`dwarves_emit.c` emits prerequisite C type definitions for tags in a CU. It tracks which structs/unions/enums/typedefs/base atomic typedefs and forward declarations have already been emitted, recursively emits dependencies before users, and avoids duplicate definitions across CUs. It is a support layer for producing valid C-like output from the generic dwarves type graph.

## Important APIs/Data Structures

- `type_emissions__init()`: initializes tracking lists and stores the active `conf_fprintf`.
- `struct type_emissions`: owns lists for emitted complex type definitions, emitted atomic base-type typedefs, emitted forward declarations, and formatting config.
- `type_emissions__find_definition()`: public lookup for an already emitted `struct type` by DWARF tag and name.
- `ftype__emit_definitions()`: emits return-type and parameter dependencies for function/subroutine types.
- `type__emit_definitions()`: emits nested/member dependencies for structs, unions, enums, and typedefs.
- `type__emit()`: prints the actual type body/declaration using `tag__fprintf()`.
- Internal helpers track definitions and forward declarations, handle shadow definitions, emit anonymous enum/struct typedef forms, and synthesize `_Atomic` typedefs for `atomic_*` base types.

## Control Flow

Emission begins with either `type__emit_definitions()` for a type tag or `ftype__emit_definitions()` for a function type. The code first checks per-type flags such as `definition_emitted` and `fwd_decl_emitted`, then consults the shared `type_emissions` lists to avoid repeating definitions already emitted for previous CUs.

`tag__emit_definitions()` follows a tag's referenced type through pointers, arrays, typedefs, modifiers, atomics, enums, structs/unions, and subroutine types. It emits only what is necessary: pointers to named structs/unions usually need forward declarations, direct struct/union use needs full definitions, function pointers need function type dependencies, and base types only emit special atomic typedefs.

`typedef__emit_definitions()` resolves the typedef target, emits dependencies first, handles anonymous enum/struct/union typedefs specially, rechecks whether recursion already emitted the typedef, then prints `typedef__fprintf()` if still needed.

`type__emit_definitions()` handles struct/union/enum definition state, disambiguates same-name different tag kinds by suffixing names, records the definition before walking members to break recursion, checks unnatural alignments, and emits member dependencies.

`type__emit()` is deliberately small: it prints the tag only when there is a name, prefix, or suffix, and passes formatting options through `conf_fprintf`.

## Dependencies

- Internal headers: `list.h`, `dwarves_emit.h`, and `dwarves.h`.
- Formatting dependencies from `dwarves.h`: `tag__fprintf()`, `typedef__fprintf()`, `enumeration__fprintf()`, and type/member traversal macros.
- Type lookup and sizing dependencies: `cu__type()`, tag predicates, `tag__type()`, `tag__ftype()`, `tag__base_type()`, `type__check_structs_at_unnatural_alignments()`, and `type__for_each_member()`.
- Standard library dependencies: `string.h`, `stdio.h`, and `asprintf()` availability through the build environment.

## Integration Points

- Consumers create one `struct type_emissions` and keep it across emitted CUs when they want cross-CU duplicate suppression.
- The code mutates `struct type` and `struct base_type` emission flags and may temporarily move their `node` list entries into tracking lists.
- It delegates actual printed syntax to the generic `__fprintf` functions, so changes in formatting behavior live mostly outside this file.
- `conf_fprintf.skip_emitting_atomic_typedefs` controls whether synthesized `typedef _Atomic ... atomic_*;` definitions are produced.
- Shadow-definition disambiguation changes `type->namespace.name` for conflicting struct/union/enum names and relies on `type__delete()` to free generated names when `suffix_disambiguation` is set.

## Risks

- Emission state is stored on type objects. Reusing a CU/type graph for multiple independent output sessions requires fresh emission flags or a fresh graph.
- The single `struct type.node` field is repurposed for emission lists; other code must not assume it remains in its original list while emission is active.
- Shadow-name disambiguation currently uses a boolean-like `suffix_disambiguation` value and formats `name__%u`, so repeated collisions may not create unique increasing suffixes beyond the first local conflict behavior.
- Forward declarations are keyed only by name, not by tag kind, which is pragmatic for struct/union usage but can suppress distinctions in unusual cases.
- Atomic base-type typedef synthesis is name-pattern based and only recognizes `atomic_` plus selected integer/bool naming conventions.

## Test/Build Signals

- Compile tests should include `asprintf()` support and ensure `dwarves_emit.c` sees the full `dwarves.h` declarations.
- Output tests should cover recursive structs, pointers to incomplete structs/unions, anonymous typedef targets, enums with and without members, function pointer typedefs, `_Atomic`/`atomic_*` base types, same-name struct/union/enum collisions, and repeated CUs.
- Formatting tests should vary `conf_fprintf.skip_emitting_atomic_typedefs`, prefixes/suffixes, and declaration/error suppression flags indirectly used by `tag__fprintf()`.
