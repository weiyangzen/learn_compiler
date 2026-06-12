# Research: sources/yasm/libyasm/objfmt.h

## Purpose

`objfmt.h` defines the object-format module contract for creating, managing, and outputting target object files.

## Important APIs/Data Structures

`yasm_objfmt_base` stores the active module pointer at the start of concrete object-format structs. `struct yasm_objfmt_module` carries metadata such as keyword, extension, default x86 mode, valid debug formats, directives, standard macros, and callbacks for create/output/destroy/default-section/new-section/section-switch/special-symbol behavior.

## Control Flow

Object creation calls the module's `create()`, then `section.c` uses callbacks to add default sections, initialize new sections, switch sections, emit the final object, and destroy object-format state.

## Dependencies

The interface references `yasm_object`, `yasm_arch`, `yasm_section`, `yasm_valparamhead`, `yasm_symrec`, `yasm_errwarns`, directives, standard macros, and `FILE` from the broader libyasm API.

## Integration Points

`section.c` dispatches object lifecycle and section directives through these macros. Parsers and object-format-specific directives pass `valparams` through this boundary.

## Risks

The inline macro `yasm_objfmt_init_new_section(section, line)` references `object` rather than its `section` parameter, which is suspicious and relies on call-site context or may be a latent macro bug. Concrete formats must keep base struct layout exact and provide callbacks consistent with the rest of object ownership.

## Test and Build Signals

Signals include creating objects for each supported architecture/format pair, valid rejection of incompatible debug formats, correct default sections, section switching, special symbol resolution, and successful object output tests.
