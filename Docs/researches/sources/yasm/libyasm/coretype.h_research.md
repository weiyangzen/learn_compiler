# Research: sources/yasm/libyasm/coretype.h

## Purpose

`coretype.h` is the central forward-declaration and core contract header for libyasm. It defines opaque core types, shared value representation, expression operators, output callback signatures, utility function declarations, and allocator hooks.

## Important APIs and Data Structures

- Opaque type declarations include `yasm_arch`, `yasm_preproc`, `yasm_parser`, `yasm_objfmt`, `yasm_dbgfmt`, `yasm_listfmt`, `yasm_bytecode`, `yasm_object`, `yasm_section`, `yasm_symtab`, `yasm_symrec`, `yasm_expr`, `yasm_intnum`, and others.
- `yasm_stdmac` associates parser/preprocessor keyword pairs with standard macro arrays.
- `yasm_assoc_data_callback` defines destroy/print callbacks for arbitrary associated data.
- `yasm_value` represents an absolute expression plus optional relocatable symbol, WRT symbol, relocation flags, sign, and size.
- `yasm_expr_op` enumerates arithmetic, bitwise, logical, comparison, and nonnumeric expression operators.
- `yasm_output_value_func` and `yasm_output_reloc_func` define object/debug-format output contracts.
- Utility declarations include merge sort, string split/case-compare helpers, duplication helpers, and `yasm_xmalloc`/`yasm_xcalloc`/`yasm_xrealloc`/`yasm_xfree` allocator hooks.

## Control Flow

Most libyasm headers include this file to share type names without exposing full struct definitions. Parser and expression code produce `yasm_expr` trees using `yasm_expr_op`; value finalization code lowers relocatable expressions into `yasm_value`; object-format output callbacks consume `yasm_value` and relocation data to write object bytes and relocation records. Allocation throughout libyasm goes through function pointers declared here, allowing replacement while preserving the "never return NULL" allocation contract.

## Dependencies

The header assumes standard C types such as `size_t` and `FILE` are available through the surrounding include stack. It references many libyasm modules by forward declaration and links semantically to `arch.h`, `preproc.h`, `parser.h`, `objfmt.h`, `dbgfmt.h`, `listfmt.h`, `errwarn.h`, `bytecode.h`, `section.h`, `symrec.h`, `expr.h`, `intnum.h`, `floatnum.h`, `linemap.h`, `valparam.h`, and `insn.h`.

## Integration Points

`coretype.h` is a foundational integration point for almost every file in libyasm. The listed bytecode files use `yasm_value`, expression operators, output callback types, and allocator hooks. Debug-format modules rely on the `yasm_dbgfmt` declarations. Object formats implement `yasm_output_value_func` and `yasm_output_reloc_func` for bytecode emission.

## Risks

Bitfield sizes in `yasm_value` constrain representable relocation metadata, including `rshift` capped by `YASM_VALUE_RSHIFT_MAX`. The comment for `sign` appears internally inconsistent, so callers should verify actual semantic use in value/output code. Because this header centralizes allocator function pointers, incorrect replacement affects the entire library. Forward declarations reduce compile coupling but can hide ownership/lifecycle mistakes until link or runtime.

## Test and Build Signals

Build signals include clean inclusion from every libyasm module and ABI compatibility for structs and callback typedefs. Runtime signals include correct relocation/value emission through object formats, expression operator handling, allocator replacement tests, and associated-data cleanup/printing paths.
