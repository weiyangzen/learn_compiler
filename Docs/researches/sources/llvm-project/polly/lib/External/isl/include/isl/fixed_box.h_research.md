# Research: sources/llvm-project/polly/lib/External/isl/include/isl/fixed_box.h

## Purpose
`fixed_box.h` declares the public interface for an opaque `isl_fixed_box`, a rectangular object described by an isl space, an offset, and a size. The interface is read/print/copy/free oriented and exposes validity and equality checks.

## Important APIs/Data Structures
The central data structure is the exported opaque `struct isl_fixed_box` typedef. Key APIs include `isl_fixed_box_get_ctx`, `isl_fixed_box_get_space`, `isl_fixed_box_is_valid`, `isl_fixed_box_get_offset`, and `isl_fixed_box_get_size`. Lifetime management is handled with `isl_fixed_box_copy` and `isl_fixed_box_free`. Comparison and serialization are provided by `isl_fixed_box_plain_is_equal`, `isl_fixed_box_read_from_str`, `isl_printer_print_fixed_box`, `isl_fixed_box_to_str`, and `isl_fixed_box_dump`.

## Control Flow
Consumers obtain or create a box, query its context/space/offset/size, optionally check validity, and then release it with `isl_fixed_box_free`. String parsing constructs a new box from a context and text. Printing flows through `isl_printer_print_fixed_box`, while `to_str` and `dump` are convenience wrappers around the same serialization concept.

## Dependencies
The file includes `isl/ctx.h`, `isl/val_type.h`, `isl/space_type.h`, and `isl/aff_type.h`. Those dependencies indicate that a fixed box is tied to an `isl_ctx`, has an `isl_space`, uses `isl_multi_aff` for offsets, and uses `isl_multi_val` for sizes. It relies on printer declarations supplied elsewhere through the included type headers or wider isl include order.

## Integration Points
`isl_fixed_box` integrates with isl's ownership annotations: getters returning isl objects are `__isl_give`, while input boxes are usually `__isl_keep`. It connects affine expressions and values into a higher-level geometric object and participates in the common isl string/printer/dump pattern used across public types.

## Risks
The structure is opaque, so callers cannot validate representation invariants directly and must use `isl_fixed_box_is_valid`. The API distinguishes plain equality from any semantic or normalized equality; callers should not assume `plain_is_equal` proves deeper mathematical equivalence. String parsing and printing depend on the implementation's accepted syntax, which is not described in this header.

## Test/Build Signals
Build coverage should verify that this header can be included in C and C++ contexts and that the dependent opaque types are available. Interface tests should parse representative strings, check validity, query space/offset/size, print back to string, compare equal boxes, and release all returned objects under isl ownership rules.
