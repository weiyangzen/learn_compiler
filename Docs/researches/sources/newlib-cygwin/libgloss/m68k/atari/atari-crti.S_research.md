# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-crti.S

## Purpose

Provides the Atari `.init` prologue that captures the basepage, reads privileged startup state, sizes memory, initializes heap/stack, shrinks the TPA, and prepares environment/argv storage.

## Important APIs and Data Structures

Exports `_init`, `_BasePage`, `_HeapPtr`, `_heapbase`, `_atari_4ba_at_prg_start`, `_atari_4be_at_prg_start`; uses weak `_stksize`, `__BSS_SEGMENT_END`, `estimate_env_and_args_memory`, and `setup_env_and_args`.

## Control Flow

It stores the basepage pointer, briefly enters supervisor mode to read system tick/global environment pointers, reserves bytes for env/argv, chooses stack allocation from `_stksize`, sets heap pointers, shrinks program memory with GEMDOS Mshrink, then calls `setup_env_and_args` before later constructor code runs.

## Dependencies

Depends on Atari basepage ABI, GEMDOS trap #1, XBIOS trap #14, linker-provided segment-end symbols, and C helpers in `atari-environ.c` that avoid heap usage during early startup.

## Integration Points

This object is installed as Atari `crti.o` and must precede crtbegin/startup fragments. It provides globals consumed by `sbrk`, `times`, and environment/argument access.

## Risks

Ordering is critical: heap and stack are not valid during the early estimate call. Incorrect `_stksize` interpretation or Mshrink failure exits the program. Supervisor-mode assumptions are Atari-specific.

## Test and Build Signals

Build signals are assembly with optional `_HAVE_INITFINI_ARRAY` naming. Runtime signals are a valid heap base, valid stack, reduced TPA, initialized `environ`, and preserved startup tick/global environment pointers.
