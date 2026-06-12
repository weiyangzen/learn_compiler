# Research: sources/newlib-cygwin/libgloss/sparc/libsys/syscallasm.h

## Purpose
This header provides SPARC assembly macros for syscall wrappers and abstracts SVR4 versus non-SVR4 assembler conventions.

## Important APIs/Data Structures
It defines section/symbol macros (`TEXT_SECTION`, `DATA_SECTION`, `ALIGN`, `GLOBAL`, `WORD`, `ASM_SYMBOL`, `ASM_PRIVATE_SYMBOL`), `SYSCALL_TRAP`, `defsyscall`, `defsyscall_r`, and `seterrno`.

## Control Flow
The wrapper macros emit a public symbol, load the syscall number into `%g1`, execute the trap, branch to error handling on carry-set, and return on success. Reentrant wrappers shift user arguments down, save the reent pointer in `%o5`, and route errors to `cerror_r`.

## Dependencies
It includes `syscall.h` and depends on SPARC register conventions, carry-bit syscall error reporting, and target assembler syntax.

## Integration Points
`template.S`, `template_r.S`, `_exit.S`, `cerror.S`, `sbrk.S`, and `libsys-crt0.S` use this as their shared assembly vocabulary.

## Risks
The reentrant convention supports only the argument count needed by current newlib wrappers. Symbol-prefix differences are compile-time, so incorrect `SVR4` selection breaks linking.

## Test/Build Signals
Build signals are successful generation/assembly of all libsys syscall stubs in SVR4 and non-SVR4 modes. Runtime checks should cover success and error paths.
