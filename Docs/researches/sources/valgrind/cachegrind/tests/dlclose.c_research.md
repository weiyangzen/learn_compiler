# Research: sources/valgrind/cachegrind/tests/dlclose.c

## Purpose
This regression test covers historical Cachegrind assertion failures when a dynamically loaded shared object was closed.

## Important APIs/Data Structures
The file uses `dlopen`, `dlsym`, `dlerror`, and `dlclose` from `<dlfcn.h>`, plus `stdio`/`stdlib` error handling. It resolves a `void (*myprint)(void)` symbol.

## Control Flow
`main` opens `./myprint.so`, resolves `myprint`, calls it, then calls `dlclose`. The assertion cited in the comment happened at the unload point.

## Dependencies
It depends on `myprint.so`, the platform dynamic loader, and `-ldl` where required by `Makefile.am`.

## Integration Points
The paired `myprint.c` builds the shared object. `dlclose.vgtest`, `dlclose.stderr.exp`, and `dlclose.stdout.exp` verify both output and lack of Cachegrind failure.

## Risks
The test assumes `myprint.so` is in the process working directory. Dynamic loader behavior and platform-specific library flags can affect portability.

## Test/Build Signals
Successful build of `dlclose` and `myprint.so`, plus passing `dlclose.vgtest`, are the primary signals.
