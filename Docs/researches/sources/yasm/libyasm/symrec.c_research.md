# Research: sources/yasm/libyasm/symrec.c

## Purpose

`symrec.c` implements Yasm symbol tables and symbol records, including uses, definitions, declarations, visibility, EQU expressions, labels, special symbols, and associated object-format data.

## Important APIs/Data Structures

Internal `sym_type` distinguishes unknown, EQU, label, current-position label, and special symbols. `struct yasm_symrec` stores name, type, status bits, visibility bits, definition/declaration/use lines, value union, size, segment, and associated data. `struct yasm_symtab` owns a HAMT for table symbols, an SLIST for non-table symbols, and a case-sensitivity flag.

## Control Flow

Creation builds an empty HAMT and defaults to case-sensitive names. Use/get/define paths call helpers that normalize case when configured and either return existing HAMT records or create new records. Definition checks for redefinition and extern conflicts, then records value data. Declaration enforces allowed visibility combinations. Parser finalization traverses used symbols and reports undefined ones or promotes them to extern if requested. Destruction frees HAMT symbols, non-table symbols, expressions, and associated data.

## Dependencies

The file depends on utility allocation, `<limits.h>`, `<ctype.h>`, `libyasm-stdint.h`, `coretype.h`, `valparam.h`, `hamt.h`, `assocdat.h`, `errwarn.h`, `intnum.h`, `floatnum.h`, `expr.h`, `symrec.h`, `bytecode.h`, `section.h`, and `objfmt.h`.

## Integration Points

Parsers and directives define labels/EQU/global/extern/common symbols through this API. Bytecodes track labels via `yasm_bc__add_symrec()`. Object formats query global names, visibility, common sizes, object-extended valparams, and labels for relocation/output.

## Risks

Case-insensitive creation lowercases names in more than one helper path, so changes must avoid double-normalization bugs. `yasm_symrec_get_label()` writes a sentinel `0xDEADBEEF` pointer on failure, which can make misuse fail loudly but is unsafe if callers ignore the return value. Visibility combinations are subtle and error line reporting depends on first definition/declaration/use tracking.

## Test and Build Signals

`duplabel-err.asm`, `externdef.asm`, expression fixtures, and undefined-symbol error tests are important signals. Build signals include object formats compiling and symbol traversal/output producing correct global names with prefixes and suffixes.
