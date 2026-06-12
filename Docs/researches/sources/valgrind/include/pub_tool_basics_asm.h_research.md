# Research: sources/valgrind/include/pub_tool_basics_asm.h

## Purpose

`pub_tool_basics_asm.h` supplies the minimal symbol-prefix and stack-note helpers needed by Valgrind tool assembly files. It mirrors the C naming scheme from `pub_tool_basics.h` while accounting for assembler-visible symbol spelling.

## Important APIs and Data Structures

The important macros are `VGAPPEND`, `VG_`, `ML_`, and `MARK_STACK_NO_EXEC`. `VG_` and `ML_` expand to `vgPlain_` and `vgModuleLocal_` names on Linux, Solaris, and FreeBSD, but to `_vgPlain_` and `_vgModuleLocal_` on Darwin because Darwin C symbols receive a leading underscore. `MARK_STACK_NO_EXEC` emits `.note.GNU-stack` on Linux and FreeBSD, with ARM using `%progbits` and other architectures using `@progbits`.

## Control Flow

There is no runtime flow. The header uses OS and architecture preprocessor branches to select symbol spelling and the assembler directive for non-executable stack metadata.

## Dependencies

It has no includes. Its definitions must stay semantically synchronized with `pub_tool_basics.h` and with the assembler syntax accepted by the target toolchain.

## Integration Points

Assembly files include this header directly so they can reference Valgrind C symbols via `VG_` and `ML_` without hand-coding platform prefixes. `MARK_STACK_NO_EXEC` integrates with the linker and executable-stack hardening behavior.

## Risks

Incorrect prefixing breaks C/assembly linkage, especially on Darwin. Incorrect `.note.GNU-stack` syntax can produce assembler failures or accidentally executable stacks. Adding a new OS or architecture requires updating these compile-time branches.

## Test and Build Signals

The strongest signal is assembling and linking all Valgrind assembly sources on each supported OS/architecture pair. Linker symbol resolution failures, executable-stack warnings, or unsupported-platform `#error` failures point to regressions.
