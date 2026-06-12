# Research: sources/valgrind/none/tests/x86/fb_test_i386_shift.h

## Purpose
This header is a macro template for shift, rotate, and double-shift tests in `fb_test_i386.c`. It validates byte, word, and long forms across count values and input flag states.

## Important APIs/Data Structures
The header expects `OP` plus optional `OP_SHIFTD`, `OP_NOBYTE`, and `OP_CC`. It generates `exec_op`, size-specific `exec_op*` helpers, and `test_OP`. `EXECSHIFT` is the central inline-assembly macro, with alternate forms for CL-count shifts, no-byte forms, and double-shift instructions.

## Control Flow
The generated `test_OP` calls `exec_op` for two base operands and shift counts from 0 through 31. `exec_op` iterates combinations of selected input flags and dispatches to long, word, and optionally byte helpers. The helpers seed EFLAGS, execute the shift/rotate, clear overflow from the captured flags when the count is not 1, and print masked results.

## Dependencies
This header depends on the including file for token-pasting macros, flag constants, `CC_MASK`, and `xxprintf`. It requires GCC 32-bit x86 inline assembly and architectural CL count handling.

## Integration Points
`fb_test_i386.c` includes this header repeatedly for `shl`, `shr`, `sar`, `rol`, `ror`, `rcl`, `rcr`, `shld`, and `shrd`. It supplies a large part of the parent executable's EFLAGS coverage.

## Risks
Overflow flag behavior is undefined for counts other than one, so the header masks it out to avoid unstable comparisons. `OP_SHIFTD` omits byte forms and limits word tests for high counts, reflecting x86 encoding and behavior constraints. Incorrect macro cleanup can affect later includes.

## Test/Build Signals
A correct integration builds as part of `fb_test_i386` and contributes stable digest data. Digest changes isolate to shift/rotate semantics when this generated output changes without other source edits.
