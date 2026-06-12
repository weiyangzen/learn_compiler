# Research: sources/llvm-project/polly/lib/External/isl/include/isl/list.h

## Purpose
`list.h` defines the macro interface used throughout isl to declare typed, reference-counted list APIs without duplicating declarations for every element type. It is a public C header scaffold: other headers instantiate `ISL_DECLARE_LIST_TYPE`, `ISL_DECLARE_LIST_FN`, `ISL_DECLARE_EXPORTED_LIST`, and read-function variants to expose `isl_<type>_list` containers.

## Important APIs/Data Structures
The main data structure is an opaque `isl_<EL>_list`, declared by macros against an opaque `struct isl_<EL>`. The generated API includes allocation, copy/free, append/insert/drop/clear/swap/reverse/concat, size queries, indexed get/set, `foreach`, `every`, `map`, `sort`, SCC traversal, string conversion, printer integration, and debug dumping. Ownership annotations are central: list-consuming functions use `__isl_take`, retained inputs use `__isl_keep`, and returned owned objects use `__isl_give`.

## Control Flow
This header has no runtime implementation. Its control flow is preprocessor-driven: clients define an element name and expand a declaration macro, which emits a complete family of prototypes. At runtime, generated list callbacks control traversal through user-supplied function pointers, especially `foreach`, `every`, `map`, `sort`, and `foreach_scc`.

## Dependencies
It depends on `isl/ctx.h` for `isl_ctx`, status and annotation types, and on `isl/printer_type.h` for `isl_printer`. It is itself a dependency of most type headers that need list declarations, including map, set, polynomial, multi, and schedule-adjacent APIs.

## Integration Points
The file is the common list declaration layer for typed containers such as `isl_map_list`, `isl_set_list`, `isl_basic_set_list`, `isl_qpolynomial_list`, and others. Printer hooks (`isl_printer_print_<EL>_list`) make list containers printable by the same printer mechanism as scalar isl objects.

## Risks
Macro-generated APIs can hide duplicate declarations or mismatched export attributes if clients choose the wrong macro variant. Callback ownership is easy to misuse: `foreach` passes an owned element to the callback, while `every` passes a kept element. List indices are signed in get/set but unsigned in insertion/drop ranges, so callers need to handle invalid values consistently.

## Test/Build Signals
Build coverage is mostly compile-time: every instantiated list type must produce valid declarations and link to matching generated implementations. Useful signals include C/C++ inclusion tests, ABI/export checks for exported list families, and runtime tests for list mutation, callback traversal, sorting, SCC grouping, string conversion, and printer output.
