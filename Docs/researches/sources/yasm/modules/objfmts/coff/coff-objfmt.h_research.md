# Research: sources/yasm/modules/objfmts/coff/coff-objfmt.h

## Purpose
Declares shared Win64 COFF unwind structures and helper functions used by the COFF object-format implementation and exception/unwind generator.

## Important APIs/Data Structures
Defines `coff_unwind_code` with opcode, register info, offset, procedure, and location; defines `coff_unwind_info` with procedure, prologue, optional exception handler, frame data, code list, and generated values.

## Control Flow
No executable control flow. The header exposes `yasm_win64__uwinfo_create`, `yasm_win64__uwinfo_destroy`, and `yasm_win64__unwind_generate`.

## Dependencies
Depends on libyasm types such as `yasm_symrec`, `yasm_value`, `yasm_section`, and `SLIST_*` list macros.

## Integration Points
Included by `coff-objfmt.c`; the implementation creates unwind info while parsing Win64 frame directives and passes it to `win64-except.c` generation code.

## Risks
Opcode values mirror the Windows x64 unwind encoding. Changing enum values or list ordering would corrupt `.xdata` generation.

## Test/Build Signals
Successful COFF builds compile users of these declarations; Win64 frame directive tests would be the behavioral signal for correctness.
