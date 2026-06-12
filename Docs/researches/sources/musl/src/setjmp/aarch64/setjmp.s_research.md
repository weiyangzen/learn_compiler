# Research: sources/musl/src/setjmp/aarch64/setjmp.s

## Purpose

Architecture-specific aarch64 assembly that saves the nonvolatile register, stack, and return-address state needed by setjmp.

## Important APIs/Data Structures

Assembly-visible labels/symbols include: `__setjmp`, `_setjmp`, `setjmp`.

## Control Flow

The assembly stores callee-saved registers, stack pointer, and return address into the jmp_buf layout, writes zero as the immediate setjmp return value, and returns to the caller. The saved layout is consumed by the matching longjmp file for the same architecture.

## Dependencies

Dependencies are limited to architecture ABI conventions, included assembler definitions, and the companion musl objects that provide the public symbol declarations.

## Integration Points

Symbols such as `__setjmp`, `_setjmp`, `setjmp` integrate this file with the setjmp/longjmp ABI, architecture-specific jmp_buf layout, and signal-aware sigsetjmp/siglongjmp wrappers.

## Risks

- Register save/restore offsets must match the architecture jmp_buf, signal frame, or thread ABI exactly; small layout drift can corrupt control flow.

- Assembler visibility, hidden labels, and syscall/trap sequences are build- and linker-sensitive across architectures.

## Test/Build Signals

- Build signal: `sources/musl/src/setjmp/aarch64/setjmp.s` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: setjmp returns 0 initially, longjmp resumes with the requested nonzero value, callee-saved registers survive, and signal-mask variants restore masks when requested.
