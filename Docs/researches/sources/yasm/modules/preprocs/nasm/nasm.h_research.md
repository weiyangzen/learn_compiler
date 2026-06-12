# Research: sources/yasm/modules/preprocs/nasm/nasm.h

## Purpose
Provides the shared NASM compatibility interface used by the imported preprocessor, expression evaluator, and Yasm glue.

## Important APIs/Data Structures
Defines NASM severity codes, warning codes, `efunc`, `ListGen`, `tokenval`, scanner token IDs, `evalfunc`, and the `Preproc` vtable. It also provides lexical macros such as `isidstart`, `isidchar`, `isnumstart`, `isnumchar`, listing level enums, `elements`, and TASM globals.

## Control Flow
This header does not execute control flow; it defines callback contracts. The NASM preprocessor receives an `efunc`, an `evalfunc`, and a `ListGen` on reset, then returns preprocessed lines through the `Preproc` vtable.

## Dependencies
Types such as `yasm_intnum` and `yasm_expr` must be available from included Yasm headers in files that include this header. TASM integration expects `tasm_compatible_mode`, `tasm_locals`, `tasm_segment`, and `tasm_get_segment_register`.

## Integration Points
`nasm-pp.c`, `nasmlib.c`, and `nasm-preproc.c` share this contract. The scanner token enum aligns preprocessor token scanning with the NASM expression evaluator.

## Risks
The header preserves NASM-era assumptions such as fixed `FILENAME_MAX`, `PREFIX_MAX`, and `POSTFIX_MAX` defaults if system headers have not supplied them. Lexical macros are behavior-critical for tokenization and numeric parsing, so changes can alter accepted assembly syntax.

## Test/Build Signals
Compilation of NASM preprocessing and evaluation code validates type and callback compatibility. Identifier, macro, numeric, and conditional tests indirectly exercise the lexical definitions.
