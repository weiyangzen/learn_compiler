# Research: sources/newlib-cygwin/libgloss/libnosys/Makefile.inc

## Purpose
Automake fragment for this target family, listing installed data, crt objects, libraries, and source membership. Generic no-system-call fallback library for bare-metal newlib links where the board does not provide real host services.

## Important APIs/Data Structures
Build variables/fragments: `multilibtool_DATA += %D%/nosys.specs`, `multilibtool_LIBRARIES += %D%/libnosys.a`, `%C%_libnosys_a_SOURCES = \`. Targets/rules visible here: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion.

## Control Flow
Build flow is declarative: autoconf/automake substitutes tool variables, object and library lists select target sources, pattern rules compile C/assembly, and install/clean targets move or remove generated CRT, libraries, linker scripts, and headers.

## Dependencies
Depends on `config.h`, `_syslist.h`, errno constants, and `warning.h` to expose link-time warnings for unimplemented stubs. It also depends on the configured compiler, assembler, archiver, linker, ranlib, install program, and generated config/status files.

## Integration Points
Built by `libnosys/Makefile.inc` into `libnosys.a` plus `nosys.specs`, commonly linked as the fallback syscall provider. Because it declares source membership, changes here can add/remove objects from installed runtime libraries.

## Risks
Object-list or install-rule drift can break target runtime packaging without changing source behavior. These stubs intentionally fail; accidentally treating them as real OS support can mask missing board ports until runtime. Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
Signals come from successful configure substitution, target build of listed objects/libraries, `install` staging, and `clean/distclean` removing generated outputs. This file has no standalone unit test.
