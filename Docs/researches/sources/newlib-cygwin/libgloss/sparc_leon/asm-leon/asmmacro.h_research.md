# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/asmmacro.h

## Purpose
This header defines LEON bare-metal trap entry and return assembly macros.

## Important APIs/Data Structures
It exports `SAVE_ALL_HEAD`, `SAVE_ALL`, `SAVE_ALL_FAST(l)`, `RESTORE_ALL`, `RESTORE_ALL_FAST`, and `WRITE_PAUSE`.

## Control Flow
Trap entry macros jump to `leonbare_trapsetup` or `leonbare_trapsetup_fast`, arranging `%l6` for normal or fast trap handling. Restore macros branch to the matching trap-return routines and clear `%l6`. `WRITE_PAUSE` emits three nops for register-write delay slots.

## Dependencies
It includes `<asm-leon/leonstack.h>` and depends on LEON trap setup/return routines defined elsewhere in the LEON runtime.

## Integration Points
LEON assembly trap files include this header to standardize how traps enter C-capable runtime code and return to interrupted execution.

## Risks
Every trap entry must begin with the save macro according to the file comment; skipping it can leave the kernel without a valid register window. Macro changes affect all trap handlers.

## Test/Build Signals
Build signals are assembly of LEON trap files that include this header. Runtime validation should exercise normal and fast trap paths and confirm register state is restored.
