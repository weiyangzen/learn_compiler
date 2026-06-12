# Research: sources/uclibc-ng/ldso/ldso/powerpc/dl-startup.h

## Purpose
Defines PowerPC dynamic-loader startup behavior and bootstrap relocation macro.

## Important APIs and Data Structures
Defines `GET_ARGV` and `PERFORM_BOOTSTRAP_RELOC`. The macro processes relocation entries, symbol values, load address, and symbol table data.

## Control Flow
Startup code initializes the PowerPC loader context and enters generic `_dl_start`. `PERFORM_BOOTSTRAP_RELOC` applies supported bootstrap relocations and exits with a relocation-type-specific error for unsupported forms.

## Dependencies
Depends on PowerPC ABI startup conventions, ELF relocation macros, relocation constants, and `_dl_exit`.

## Integration Points
Included by generic loader startup for PowerPC and paired with the PowerPC PLT/GOT implementation in `dl-sysdep.h` and `elfinterp.c`.

## Risks
PowerPC has complex PLT layouts; bootstrap relocation must be consistent with linker output. Incorrect argv extraction affects the program-visible initial stack.

## Test and Build Signals
Build PowerPC ldso and run dynamically linked executables, including PIE if supported. Startup should reach user code after self-relocation.
