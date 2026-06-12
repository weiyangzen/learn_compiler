# Research: sources/llvm-project/polly/lib/External/isl/isl_obj.c

## Purpose
Defines vtables that let heterogeneous ISL objects be copied, printed, freed, and in many cases added through one `isl_obj` abstraction.

## Important APIs/Data Structures
Important data structures are the exported `isl_obj_*_vtable` instances for values, maps, union maps, sets, union sets, piecewise multi-affines, none, piecewise quasipolynomials, union quasipolynomials, folds, union folds, and schedules. Each vtable supplies copy, add, print, and free callbacks where meaningful.

Observed local symbols/macros: isl_obj_val_copy, isl_obj_val_free, isl_obj_val_print, isl_obj_val_add, isl_obj_vtable, isl_obj_map_copy, isl_obj_map_free, isl_obj_map_print, isl_obj_map_add, isl_obj_union_map_copy, isl_obj_union_map_free, isl_obj_union_map_print, isl_obj_union_map_add, isl_obj_set_copy, isl_obj_set_free, isl_obj_set_print, isl_obj_set_add, isl_obj_union_set_copy.

## Control Flow
Control flow is uniform by type: each static callback casts `void *` to the concrete ISL type, delegates to the concrete copy/free/print/add API, and is then assembled into a vtable. Types without addition either return `NULL` or leave the add slot null, as for schedules.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/val.h, isl/aff.h, isl/set.h, isl/map.h, isl/union_set.h, isl/union_map.h, isl/polynomial.h, isl/schedule.h, isl/obj.h.

## Integration Points
This file integrates `isl/obj.h` with many public ISL domains: val, aff/map/set, union map/set, polynomial, and schedule. It is a dispatch table layer rather than an algorithmic module.

## Risks
Risks include incorrect casts, mismatched ownership of add operations that consume both operands, and adding a new object kind without a complete vtable contract. Since callbacks use `void *`, type errors are compile-time invisible.

## Test/Build Signals
Build signal is successful compilation with all included public type declarations. Tests should exercise object copy/free/print/add dispatch for each vtable, including unsupported-add behavior for `none` and schedule objects.
