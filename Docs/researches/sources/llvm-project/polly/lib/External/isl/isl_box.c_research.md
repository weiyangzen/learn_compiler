# Research: sources/llvm-project/polly/lib/External/isl/isl_box.c

## Purpose

`isl_box.c` implements `isl_fixed_box`, a fixed-size rectangular box abstraction for sets and map ranges. It can derive simple fixed box hulls, lattice tiles, and YAML/string serialization for fixed boxes.

## Important APIs/Data Structures

- `struct isl_fixed_box` stores `isl_multi_aff *offset` and `isl_multi_val *size`.
- Lifecycle and accessors include `isl_fixed_box_free()`, `isl_fixed_box_copy()`, `isl_fixed_box_get_ctx()`, `isl_fixed_box_get_space()`, `isl_fixed_box_is_valid()`, `isl_fixed_box_get_offset()`, and `isl_fixed_box_get_size()`.
- Hull/tile APIs include `isl_map_get_range_simple_fixed_box_hull()`, `isl_set_get_simple_fixed_box_hull()`, `isl_map_get_range_lattice_tile()`, and `isl_set_get_lattice_tile()`.
- `struct isl_size_info` carries one-dimensional range analysis state, including candidate size, offset, contracted basic set, and stride expansion maps.
- YAML support is exposed through `isl_printer_print_fixed_box()` and the template-generated read-from-string functions.

## Control Flow

Fixed box construction starts with zero offsets and sizes in the map range space. For simple hulls, each output dimension is projected, equality-detected, optionally stride-contracted, and wrapped into a basic set. The code scans lower-bound constraints, derives candidate offsets, maximizes the extent expression over the original set, and keeps the smallest integer size. If a valid integer size cannot be found, the box is invalidated by NaN offsets and infinite sizes.

Lattice tiles follow a simpler path: each output dimension asks isl for range stride information and stores the stride and offset as the fixed box extent. Set APIs treat sets as zero-domain maps and then project the artificial domain out of the result.

## Dependencies

The file depends on values, spaces, private map and affine internals, constraints, ILP/max-value routines, fixed-box public declarations, printers, streams, and YAML/read templates. It also depends on `isl_constraint_get_bound()` from constraint handling.

## Integration Points

Fixed boxes are used by isl consumers that need compact range summaries, such as array/tile analysis. The constraint and ILP integration provides extents from polyhedral descriptions, while printer/stream integration makes boxes serializable as YAML fields `offset` and `size`.

## Risks

Validity is encoded by NaN offsets, so all mutators must check validity before overwriting meaningful failure state. Size inference only considers suitable lower bounds and requires integer maximum values, so it may return invalid even when a more complex fixed box exists. Stride contraction and expansion must preserve the original domain-dependent offset. Serialization accepts repeated keys by letting the last one win.

## Test/Build Signals

Build signals include successful template instantiation for YAML printing/reading. Runtime signals include valid boxes for rectangular sets, invalid boxes for ranges without fixed finite extent, correct stride tiles, stable round-trips through printing and reading, and no crashes when maps contain unknown divs eliminated before bound extraction.
