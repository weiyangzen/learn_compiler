# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-crt0.S

## Purpose

Adds the Atari-specific late startup bridge that calls user `main(argc, argv)` after constructor processing and records the program return code for final TOS termination.

## Important APIs and Data Structures

Exports `__call_main_with_argc_argv` in `.init` and `_exit`. Uses global `_atari_argv`, `_atari_argc`, `exit`, and `_program_return_code`.

## Control Flow

After earlier `.init` fragments and crtbegin constructors, it pushes `_atari_argv` and `_atari_argc`, calls `main`, passes the return value to `exit`, and traps on impossible return. `_exit` stores its argument in `_program_return_code` and falls through to later finalization code.

## Dependencies

Depends on `atari-crti.S` having initialized `_atari_argc` and `_atari_argv`, and on `atari-crtn.S` consuming `_program_return_code` in `.fini`.

## Integration Points

Linked as Atari `crt0.o` by `Makefile.in`. It is the handoff between newlib constructor/destructor machinery, Atari environment parsing, and final GEMDOS Pterm behavior.

## Risks

The file assumes `.init`/`.fini` fragment ordering and a 32-bit stack ABI. If `_exit` is called before `.fini` runs, the code relies on following crt objects to complete termination.

## Test and Build Signals

Signals include `main` receiving parsed Atari arguments, `exit(main_return)` running destructors, and the eventual TOS program return code matching `_program_return_code`.
