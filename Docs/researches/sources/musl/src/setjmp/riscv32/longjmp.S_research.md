# Research: sources/musl/src/setjmp/riscv32/longjmp.S

## Purpose

Architecture-specific riscv32 assembly that restores saved execution context and resumes through longjmp.

## Important APIs/Data Structures

Assembly-visible labels/symbols include: `__longjmp`, `_longjmp`, `longjmp`.

Important macros/constants in this file include: `FLX`, `FLX`.

## Control Flow

The assembly loads the saved register set from the jmp_buf layout, normalizes the requested return value where needed, restores stack/control registers, and branches back to the saved program counter. The exact registers and offsets are architecture-specific, so the control path is intentionally straight-line with minimal conditional work.

## Dependencies

Behavior depends on conditional compilation paths.

## Integration Points

Symbols such as `__longjmp`, `_longjmp`, `longjmp` integrate this file with the setjmp/longjmp ABI, architecture-specific jmp_buf layout, and signal-aware sigsetjmp/siglongjmp wrappers.

## Risks

- Register save/restore offsets must match the architecture jmp_buf, signal frame, or thread ABI exactly; small layout drift can corrupt control flow.

- Assembler visibility, hidden labels, and syscall/trap sequences are build- and linker-sensitive across architectures.

## Test/Build Signals

- Build signal: `sources/musl/src/setjmp/riscv32/longjmp.S` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: setjmp returns 0 initially, longjmp resumes with the requested nonzero value, callee-saved registers survive, and signal-mask variants restore masks when requested.
