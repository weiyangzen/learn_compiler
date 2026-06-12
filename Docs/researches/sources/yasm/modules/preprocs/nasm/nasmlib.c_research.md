# Research: sources/yasm/modules/preprocs/nasm/nasmlib.c

## Purpose
Implements small NASM compatibility library routines needed by the preprocessor and evaluator: number parsing, source-location storage, quoting, and string concatenation.

## Important APIs/Data Structures
`nasm_readnum` parses NASM integer syntax into `yasm_intnum`; `nasm_readstrnum` parses character constants. Source state is held in static `file_name` and `line_number` accessed by `nasm_src_set_fname`, `nasm_src_get_fname`, `nasm_src_set_linnum`, `nasm_src_get_linnum`, and `nasm_src_get`. Utility functions are `nasm_quote` and `nasm_strcat`.

## Control Flow
Numeric parsing trims whitespace, handles an embedded leading `-`, identifies radix from prefixes or suffixes, validates digits, delegates conversion to Yasm intnum constructors, and applies negation if needed. Source-location helpers update or compare the current NASM source position for `%line` emission and diagnostics.

## Dependencies
The file depends on Yasm allocation and integer APIs, C character classification, and declarations from `nasm.h`/`nasmlib.h`.

## Integration Points
`nasm-pp.c` uses number parsing for `%assign`, `%if`, and token scanner behavior. `nasm-preproc.c` uses source getters to emit `%line` directives and attach diagnostics to the current logical source.

## Risks
`nasm_readnum` temporarily writes NUL into the caller's string while converting, so callers must pass mutable buffers. Source location is stored globally and is not reentrant. Character classification uses `char` values directly, which can be sensitive to signed-char non-ASCII inputs.

## Test/Build Signals
`nasmpp-bigint.asm` and `nasmpp-decimal.asm` exercise large integer and decimal paths. Error and include tests exercise source-location reporting through the global state helpers.
