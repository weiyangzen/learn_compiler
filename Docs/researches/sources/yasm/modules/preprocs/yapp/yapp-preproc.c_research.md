# Research: sources/yasm/modules/preprocs/yapp/yapp-preproc.c

## Purpose
Implements YAPP, an alternate NASM-style preprocessor module focused on token streaming, simple `%define`, parameterized defines, `%ifdef`/`%ifndef`, and limited line/include directive behavior.

## Important APIs/Data Structures
`yasm_preproc_yapp` is the module wrapper. `YAPP_Macro` stores macro token lists, parameter lists, type, arity, fill count, and recursion state. Token streams are stored as `source` nodes in `SLIST` heads for output, macro bodies, and parameters. `macro_table` is a `HAMT`. Conditional output is tracked by `YAPP_Output` values on `output_head`.

## Control Flow
`yapp_preproc_create` opens input, initializes the lexer, output stacks, source queues, and macro table, then seeds a line directive. `yapp_preproc_input` lexes tokens until enough output is buffered or EOF, dispatching directives in `YAPP_STATE_INITIAL`. Identifiers trigger macro expansion when defined; `%define` builds macro and parameter token lists; `%undef`, `%ifdef`, `%ifndef`, `%else`, `%elifdef`, `%elifndef`, and `%endif` update state. Buffered source nodes are drained into the caller's buffer.

## Dependencies
Depends on Yasm core APIs, `yapp-preproc.h`, generated lexer declarations in `yapp-token.h`, `HAMT`, BSD-style `SLIST`, and external lexer globals `yapp_preproc_current_file` and `yapp_preproc_line_number`.

## Integration Points
Registers `yasm_yapp_LTX_preproc` with keyword `yapp`. Tests invoke it using `./yasm -e -r yapp -`. The lexer produced from `yapp-token.l` supplies tokens and `set_inhibit` for suppressed conditional branches.

## Risks
Several module callbacks are TODO: included-file reporting, preinclude, predefine, undefine, built-in define, and standard macro injection. `yapp_preproc_destroy` does not clean macro tables or queued tokens. Parameter expansion is manual and partial, with comments noting unsupported constructs. Static state in `yapp_preproc_input` can persist across instances.

## Test/Build Signals
YAPP tests cover raw pass-through, comments, plain and chained defines, recursive defines, parameterized defines, conditionals, includes, and recursive include guards. Build signals include generation of `yapp-token.c` and registration of module `preproc_yapp`.
