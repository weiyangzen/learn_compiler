# Research: sources/newlib-cygwin/libgloss/spu/crt0.S

## Purpose
SPU C runtime entry code. It saves the local-store base, optionally DMA-copies C99 argv data for `_STD_MAIN`, initializes stack and frame state, calls `_init`, registers `_fini`, optionally starts profiling, calls `main`, then exits.

## Important APIs/Data Structures
- Assembly/global labels: `_start`.
- Macros/constants include `MFC_TAG_UPDATE_ALL`, `MFC_GET_CMD`, `TAGID`, `TAGMASK`.

## Control Flow
Execution starts at `_start`; optional argv DMA is issued and waited on, parameters are preserved, stack/backchain state is initialized, `_init` and `atexit(_fini)` are called, profiling setup is conditional, then `main` and `exit` are invoked.

## Dependencies
- No external include dependencies are visible beyond the file contents.

## Integration Points
- Linked into SPU executables as startup/constructor/destructor support before user `main` runs.

## Risks
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: `sources/newlib-cygwin/libgloss/spu/Makefile.in` compiles `.c`, `.s`, and `.S` files and archives wrapper objects into `libgloss.a`.
- Runtime signal: successful SPU execution depends on PPE assist handling of the JSRE or Linux stop codes and correct errno/result writeback.
