# Research: sources/llvm-project/polly/lib/External/isl/isl_union_print_templ.c

## Purpose

`isl_union_print_templ.c` is a print template for union expression types. It formats a union in isl syntax by printing parameter declarations followed by a semicolon-delimited body containing each part.

## Important APIs and Data Structures

- `FN(print_body_wrap,BASE)` prints one `PART` and handles semicolon separation through `struct isl_union_print_data`.
- `FN(print_body_union,BASE)` prints the surrounding set delimiters and iterates all parts.
- `FN(FN(print_union,BASE),isl)` prints parameters with `print_param_tuple()` and then prints the union body.
- The file uses `s_open_set`, `s_close_set`, and `FN(print_body,BASE)` from the including print infrastructure.

## Control Flow

The top-level generated print function gets a copy of the union space, emits parameter tuple syntax, frees the space, and delegates to `print_body_union`. `print_body_union` initializes `first = 1`, iterates over all parts with `FN(FN(UNION,foreach),BASE)`, and each callback prints a separator after the first item, prints the part body, frees the copied part, and reports printer validity.

## Dependencies

The file includes `isl_union_macro.h` and depends on the including source to define `BASE`, `UNION`, `PART`, `FN`, `struct isl_union_print_data`, string delimiter arrays, and part-body printing callbacks. It also uses `isl_printer` and space-print helpers.

## Integration Points

This template integrates union expression containers with isl's printer subsystem. It is used by generated union types to share identical isl-format rendering logic while delegating part-specific rendering to the base print implementation.

## Risks

The main risk is ownership in callbacks: `foreach` supplies copied parts and `print_body_wrap` must free them even after printing. Printer errors are encoded as a null printer and converted to `isl_stat_error`, so missing checks can hide formatting failures. The output order follows hash iteration and should not be assumed stable unless the underlying union implementation guarantees ordering elsewhere.

## Test and Build Signals

Build tests should cover all template instantiations. Print tests should check empty unions, multi-part unions with semicolon separators, parameter declarations, and propagation of printer failures. Round-trip parser tests are useful where the printed syntax is expected to be parseable.
