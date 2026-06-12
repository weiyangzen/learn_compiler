# Research: sources/pahole/dwarves_emit.h

## Purpose

`dwarves_emit.h` declares the small public interface for C type-definition emission. It lets callers initialize emission state, emit prerequisite definitions for types or function types, print a type, and query whether a named definition was already emitted.

The header intentionally exposes only the `struct type_emissions` state container and a narrow set of functions implemented in `dwarves_emit.c`.

## Important APIs/Data Structures

- `struct type_emissions`: tracks emitted `struct type` definitions, emitted `struct base_type` atomic typedef definitions, emitted forward declarations, and the active `struct conf_fprintf`.
- `type_emissions__init()`: initializes all lists in `struct type_emissions` and attaches formatting configuration.
- `ftype__emit_definitions()`: emits dependencies for a function/subroutine type.
- `type__emit_definitions()`: emits dependencies for a type tag.
- `type__emit()`: prints a type declaration/body with optional prefix and suffix.
- `type_emissions__find_definition()`: finds an already emitted type definition by DWARF tag and name.

## Control Flow

A caller allocates or embeds `struct type_emissions`, initializes it with `type_emissions__init()`, then passes the same state to `type__emit_definitions()` or `ftype__emit_definitions()` before printing requested types. The implementation uses the lists to suppress duplicates and to decide when forward declarations are enough.

`type__emit()` is the final print helper and does not itself manage dependency ordering; callers should emit definitions first when valid standalone C output is required.

## Dependencies

- Standard headers: `stdio.h` for `FILE` and `stdint.h` for fixed-width integer types.
- Internal list infrastructure: `list.h`.
- Forward declarations from the main model: `struct cu`, `struct ftype`, `struct tag`, `struct type`, and `struct conf_fprintf`.
- The implementation depends on `dwarves.h`, but the header avoids including it directly beyond forward declarations.

## Integration Points

- Used by tools that emit C headers or C-like type descriptions from loaded CUs.
- Shares mutable emission state with `struct type` and `struct base_type` objects through list nodes and emitted flags in the implementation.
- `conf_fprintf` connects this emission API to the generic formatting policy used by the rest of dwarves.

## Risks

- `struct type_emissions` stores intrusive list heads; it must be initialized before use and should not be shallow-copied while active.
- The emission state is intended to live at least as long as the CU/type objects whose nodes are placed on its lists.
- The API does not provide a reset/cleanup function; callers that need independent emission passes must manage fresh state and type flags carefully.

## Test/Build Signals

- Header compile tests should include this file from C files that do not include `dwarves.h` first, validating the forward declarations are sufficient for declarations.
- Functional tests are in the implementation surface: initialize state, emit definitions for representative type graphs, and verify duplicate suppression across repeated calls.
