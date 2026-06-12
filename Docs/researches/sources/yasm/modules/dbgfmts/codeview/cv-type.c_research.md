# Research: sources/yasm/modules/dbgfmts/codeview/cv-type.c

## Purpose
`cv-type.c` generates CodeView type information for Yasm's CodeView debug format. In this subset it emits the `.debug$T` type section with the CodeView version header and a first non-primitive type record for label symbols.

## Important APIs/data structures
The file defines `enum cv_reservedtype` for primitive CodeView type indexes, `enum cv_leaftype` for CodeView leaf record tags, `cv_leaf` as a small typed record with a format string, and `cv_type` as an indexed sequence of leaves. The public entry point is `yasm_cv__generate_type(yasm_object *object)`, which creates or retrieves `.debug$T` and appends type bytecode. Bytecode behavior is provided by `cv_type_bc_callback`, with destroy, print, length, expand, and output hooks.

The leaf format mini-language is central: `b`, `h`, and `w` emit integer fields of 1, 2, and 4 bytes; `L` recurses into a subleaf; `T` emits a referenced `cv_type` index; `S` emits a length-prefixed string.

## Control flow
`yasm_cv__generate_type()` obtains `.debug$T`, creates type index `CV_FIRST_NONPRIM`, appends a near label leaf from `cv_leaf_create_label(0)`, wraps the type in common bytecode, finalizes it with `yasm_cv__append_bc()`, and calculates its length. Length calculation accounts for the initial version field on the first non-primitive record, each leaf's encoded size, and padding to a 4-byte boundary. Serialization emits version 4 for the first record, writes the record length, serializes each leaf, and pads with CodeView `LF_PAD` bytes.

## Dependencies
The implementation depends on Yasm core allocation, bytecode, object, section, architecture integer-output, and internal-error APIs from `util.h`, `libyasm.h`, and `cv-dbgfmt.h`.

## Integration points
The generated `.debug$T` section is consumed by CodeView symbol generation elsewhere in the CodeView module. It must share `yasm_cv__append_bc()` offset behavior and the object architecture's byte order. Type indexes start at `0x1000`, matching CodeView's non-primitive type index convention.

## Risks
The format mini-language is compact but unchecked beyond internal errors, so malformed future leaves can corrupt output. Strings are truncated to 255 bytes with a one-byte length, and comments note uncertainty around CodeView 4 versus CodeView 5 field widths. The padding switch intentionally falls through; changes there can silently alter binary layout.

## Test/build signals
This file is built as part of the CodeView debug format module, not the DWARF2 module in this work item. The closest listed behavioral signal is `sources/yasm/modules/dbgfmts/codeview/tests/cv8-multi.asm`, which exercises CodeView 8 debug behavior and indirectly depends on valid CodeView type records for debug output consumers.
