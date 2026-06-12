# Research: sources/yasm/modules/preprocs/nasm/nasm-pp.h

## Purpose
Declares the public control surface of the imported NASM preprocessor implementation for use by Yasm glue code.

## Important APIs/Data Structures
The header declares pre-injection helpers `pp_pre_include`, `pp_pre_define`, `pp_pre_undefine`, `pp_builtin_define`, `pp_extra_stdmac`, the exported `Preproc nasmpp` function table, and `nasm_preproc_add_dep` for include dependency capture.

## Control Flow
Callers seed preprocessor state before or after `nasmpp.reset` by pushing includes, defines, undefines, built-ins, and standard macros. During preprocessing, `nasm-pp.c` invokes `nasm_preproc_add_dep` when an include is encountered.

## Dependencies
This header depends on `Preproc` from `nasm.h` being visible before inclusion. Implementations rely on NASM allocation wrappers and Yasm preprocessor glue outside this header.

## Integration Points
`nasm-preproc.c` includes this header to expose the NASM module callbacks as Yasm `yasm_preproc_module` methods. The imported implementation in `nasm-pp.c` defines the declared API.

## Risks
The API accepts mutable `char *` for define and undefine operations, and implementations temporarily edit definition strings around `=`, so callers should pass writable copies. The dependency callback crosses from imported code back into Yasm glue and must remain available whenever includes are processed.

## Test/Build Signals
Any NASM preprocessor build validates symbol agreement between this header and `nasm-pp.c`/`nasm-preproc.c`. Include dependency and command-line define behavior are indirectly covered by assembler preprocessing tests.
