# Research: sources/yasm/modules/preprocs/yapp/yapp-token.h

## Purpose
Defines token numbers and semantic value storage shared between the YAPP lexer and preprocessor.

## Important APIs/Data Structures
`YYSTYPE` contains string values, integer string/value pairs, and floating string/value pairs. Token defines cover literals (`INTNUM`, `FLTNUM`, `STRING`, `IDENT`, `WHITESPACE`), preprocessor directives (`DEFINE`, `IFDEF`, `INCLUDE`, etc.), and operators (`LEFT_OP`, `RIGHT_OP`, `SIGNDIV`, `SIGNMOD`, `UNARYOP`). Declares `yapp_preproc_lval`, lexer file/line globals, and `yapp_preproc_lex`.

## Control Flow
The generated lexer fills `yapp_preproc_lval`, updates file/line globals, and returns these token IDs to `yapp_preproc_input`.

## Dependencies
Must stay synchronized with the generated lexer source from `yapp-token.l` and with switch cases in `yapp-preproc.c`.

## Integration Points
Included directly by `yapp-preproc.c`. Build rules list this header with YAPP sources and generate `yapp-token.c`.

## Risks
Changing token numbers can break lexer/preprocessor ABI. Many declared tokens are not handled by current YAPP logic, so new lexer emissions may hit default paths or syntax errors.

## Test/Build Signals
YAPP preprocessing tests validate a subset of token emissions: identifiers, numbers, strings, whitespace, comments, `%define`, `%ifdef`, `%ifndef`, `%include`, and line handling.
