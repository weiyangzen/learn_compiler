# Research: sources/newlib-cygwin/newlib/libc/machine/spu/c99ppe.h

## Purpose
Defines the SPU-to-PPE C99 service ABI used by the SPU libc shims to ask the host PPE side to perform file, stdio, formatted I/O, and process-like services.

## Important APIs/Data Structures
Important service constants/macros include `SPE_C99_SIGNALCODE`, `SPE_C99_OP_SHIFT`, `SPE_C99_OP_MASK`, `SPE_C99_DATA_MASK`, `SPE_C99_CLEARERR`, `SPE_C99_FCLOSE`, `SPE_C99_FEOF`, `SPE_C99_FERROR`, `SPE_C99_FFLUSH`, `SPE_C99_FGETC`, `SPE_C99_FGETPOS`, `SPE_C99_FGETS`, `SPE_C99_FILENO`, `SPE_C99_FOPEN`, `SPE_C99_FPUTC`, `SPE_C99_FPUTS`, `SPE_C99_FREAD`, `SPE_C99_FREOPEN`, `SPE_C99_FSEEK`, `SPE_C99_FSETPOS`, `SPE_C99_FTELL`, `SPE_C99_FWRITE`, `SPE_C99_GETC`, `SPE_C99_GETCHAR`, `SPE_C99_GETS`, `SPE_C99_PERROR`, `SPE_C99_PUTC`, `SPE_C99_PUTCHAR`, `SPE_C99_PUTS`, `SPE_C99_REMOVE`, plus 25 more. Types include `spe_reg128`, `_reent`. External helper declarations include none visible.

## Control Flow
There is no runtime flow in the header; call sites populate small argument records, pass a signal code and operation code to `__send_to_ppe`, and interpret the integer or pointer-like return value.

## Dependencies
Depends on SPU/PPE mailbox or signal service conventions, the generated syscall/service numeric assignments in this header, and assembly helpers that marshal variable arguments.

## Integration Points
Every SPU stdio wrapper in this work item includes or follows this contract, making the header the central integration point between libc call signatures and PPE service dispatch.

## Risks
Risks are ABI packing and opcode drift. The argument structures in C files use explicit padding, so a changed constant, alignment rule, or host-side decoder layout can corrupt requests.

## Test/Build Signals
Build signals are clean inclusion by all SPU stdio wrappers. Runtime signals are successful host-serviced file operations and formatted I/O with correct return values and errno behavior.
