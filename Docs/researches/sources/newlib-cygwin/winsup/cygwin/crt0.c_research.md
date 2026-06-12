# Research: sources/newlib-cygwin/winsup/cygwin/crt0.c

## Purpose

`crt0.c` provides the application entry point that hands control from the Windows CRT startup symbol to Cygwin's runtime initialization.

## Important APIs/Data Structures

- `mainCRTStartup()` is the primary entry point.
- `WinMainCRTStartup` aliases `mainCRTStartup`.
- External `main(int, char **)` is passed to Cygwin startup.
- `cygwin_crt0(int (*main)(int, char **))` performs runtime setup.
- Premain symbols `cygwin_premain0` through `cygwin_premain3` are referenced for linker inclusion.

## Control Flow

Windows starts at `mainCRTStartup`. The function calls `cygwin_crt0(main)`. The remaining premain calls are unreachable in normal control flow; they exist to force inclusion of selected mode/startup objects such as binmode.

## Dependencies

- `winlean.h` for minimal Windows declarations.
- `<sys/cygwin.h>` for Cygwin startup and premain declarations.
- The linker must resolve `main` and the premain symbols.

## Integration Points

- Bridges executable startup into `dcrt0.cc` through `cygwin_crt0`.
- Allows both console and GUI subsystem entry names to share Cygwin initialization.
- Participates in startup-library selection by keeping premain hooks reachable to the linker.

## Risks

- Any failure to resolve the correct `cygwin_crt0` or `main` changes process startup behavior entirely.
- The forced premain references are intentionally dead code; compiler/linker optimization assumptions must preserve the desired inclusion effect.

## Test/Build Signals

- Build/link tests should verify both `mainCRTStartup` and `WinMainCRTStartup` are present.
- Startup smoke tests should confirm user `main` runs through Cygwin initialization rather than directly.
- Mode-library link tests should confirm premain providers are included as intended.
