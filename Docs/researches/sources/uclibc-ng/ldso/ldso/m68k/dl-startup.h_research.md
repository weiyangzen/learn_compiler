# Research: sources/uclibc-ng/ldso/ldso/m68k/dl-startup.h

## Purpose
Defines m68k dynamic-loader process entry and bootstrap relocation behavior. It supplies the `_start` assembly fragment that calls `_dl_start` and the `_dl_start_user` handoff that enters the resolved application entry point.

## Important APIs and Data Structures
Important definitions are `PCREL_OP`, `GET_ARGV`, `NO_FUNCS_BEFORE_BOOTSTRAP`, `and PERFORM_BOOTSTRAP_RELOC. The bootstrap relocator consumes ELF_RELOC`, relocation addresses, symbol values, and the loader load address.

## Control Flow
The `_start assembly passes the initial stack to _dl_start. _dl_start_user adjusts skipped arguments`, `arranges the finalizer pointer`, `and jumps to the user program. During self-relocation`, `PERFORM_BOOTSTRAP_RELOC applies R_68K_8`, `R_68K_16`, `R_68K_32`, `R_68K_PC8`, `R_68K_PC16`, `R_68K_PC32`, `R_68K_GLOB_DAT`, `R_68K_JMP_SLOT`, `and R_68K_RELATIVE`, exiting on unsupported types.

## Dependencies
Depends on m68k inline assembly syntax, `ELF_R_TYPE`, `_dl_exit`, and loader startup code that invokes the macro before normal function calls are safe.

## Integration Points
Included by generic `dl-startup.c` for m68k builds. It connects kernel entry state to the C loader and supplies the minimal relocation operations needed to make the loader executable.

## Risks
The PC-relative helper must preserve exact m68k semantics and width handling. Incorrect argument-stack adjustment or bootstrap relocation can fail before diagnostics are available.

## Test and Build Signals
Build with an m68k target and run a dynamically linked program. Useful runtime signals include loader self-relocation, correct argv delivery, and successful transfer to an executable with relative and PLT/GOT relocations.
