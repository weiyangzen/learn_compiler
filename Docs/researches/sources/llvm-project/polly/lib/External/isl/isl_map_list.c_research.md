# Research: sources/llvm-project/polly/lib/External/isl/isl_map_list.c

## Purpose

`isl_map_list.c` instantiates isl's generic list templates for `isl_basic_map`, `isl_map`, and `isl_union_map`. It does not implement custom list algorithms; instead, it selects element types and base names so the shared list template emits the corresponding typed list APIs.

## Important APIs and Data Structures

- For `isl_basic_map`, the file defines `EL isl_basic_map` and `EL_BASE basic_map`, then includes `<isl_list_templ.h>` and `<isl_list_templ.c>`.
- For `isl_map`, it defines `EL isl_map` and `EL_BASE map`, includes the same list template, and additionally includes `<isl_list_read_templ.c>` to generate read support.
- For `isl_union_map`, it defines `EL isl_union_map` and `EL_BASE union_map`, then includes the list template implementation.
- The generated list types are declared through `<isl/list.h>` and public element types are pulled from `<isl/map.h>` and `<isl/union_map.h>`.

## Control Flow

The control flow is compile-time macro expansion. The file repeatedly undefines and redefines `EL` and `EL_BASE`, includes the list declaration template, and then includes the list implementation template for each selected element type.

Only `isl_map_list` gets the read-template inclusion in this file, so map lists gain generated parsing/read helpers here while basic-map and union-map lists only get the generic list operations emitted by `isl_list_templ.c`.

## Dependencies

The file depends on isl's generic list template headers and implementations, plus the public map and union-map declarations. The generated code depends on element-level reference counting, copy/free conventions, equality or print/read hooks expected by the list templates, and the macro naming scheme driven by `EL_BASE`.

## Integration Points

The generated list APIs are used wherever isl needs ordered collections of basic maps, maps, or union maps. In the files in this work item, `isl_map_simplify.c` uses `isl_map_list` when constructing a list for `isl_map_unshifted_simple_hull_from_map_list()`, and `isl_map_private.h` declares helpers using `isl_basic_map_list`.

## Risks

Because this file is pure template instantiation, most risk is in macro hygiene. Missing `#undef`/`#define` sequencing would generate incorrectly named APIs or bind one element type to another's base name. The asymmetry where only `isl_map` includes read support is intentional here; adding or removing read-template inclusions changes public API surface and parser availability.

## Test and Build Signals

Build signals are successful generation and linkage of `isl_basic_map_list`, `isl_map_list`, and `isl_union_map_list` symbols. Test signals include allocation, append/insert/drop/free behavior for all three list types, parser/read coverage for map lists, and downstream use through code that consumes `isl_basic_map_list` or `isl_map_list`.
