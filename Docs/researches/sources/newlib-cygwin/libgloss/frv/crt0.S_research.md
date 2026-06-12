# Research: sources/newlib-cygwin/libgloss/frv/crt0.S

## Purpose
Provides the frv program entry code. It establishes the initial runtime state, clears or prepares memory as required, calls initialization hooks, transfers control to `main`, and routes the return value to the architecture exit path. The file is 276 lines and belongs to the `frv` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `__start`, `_start`, `__dso_handle`, `__start_cmp`, `__frv_fixptrs`, `__frv_fix_usrptrs`, `EXT`.
- Included interfaces: `<frv-asm.h>`.
- Important macros/constants: `FDPIC`, `FDPIC`, `HSR_ICE`, `HSR_DCE`, `HSR_CBM`, `HSR_EIMM`, `HSR_EDMM`, `HSR_EMEM`, `HSR_RME`, `HSR_SA`, `HSR_FRN`, `HSR_GRN`, `HSR_FRHE`, `HSR_FRLE`, `HSR_GRHE`, `HSR_GRLE`, `HSR_CLEAR`, `HSR_SET`, ... .

## Control flow
- Startup begins at `_start` or `__start`, performs architecture-specific register/stack/BSS setup, then calls C initialization and `main` before falling into `exit` or `_exit`.

## Dependencies
- Direct includes are `<frv-asm.h>`.
- Runtime/link dependencies: BSS boundary symbols, user program `main`.

## Integration points
- Integrated as the first runtime object on the link line; libc and user code depend on it to enter `main` with initialized runtime state.

## Risks
- Startup code is tightly coupled to linker symbols, stack layout, and ABI register conventions, so small instruction-order changes can prevent any program from starting.

## Test/build signals
- Startup validation is a linked hello-world or constructor/destructor program that reaches `main`, initializes BSS/data, and exits with the expected status.

## File-Specific Notes
- Notable implementation tokens are `main`, `__stack`, `__bss_start`.
- Source comments identify the component as: crt0.S -- startup file for frv.
