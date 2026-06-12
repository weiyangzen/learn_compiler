# Research: sources/uclibc-ng/libm/kvx/fegetenv.c

## Purpose

`fegetenv` snapshots the KVX floating-point environment bits represented in `$cs`.

## Important APIs and Data Structures

The API is `fegetenv(fenv_t *envp)`. It stores only `FE_ALL_EXCEPT | FE_RND_MASK` from the `$cs` register.

## Control Flow

It reads `$cs`, masks exception flags and rounding mode, stores the result in `*envp`, and returns zero.

## Dependencies

These KVX files depend on `<fenv.h>`, KVX compiler builtins `__builtin_kvx_get` and `__builtin_kvx_wfxl`, the special register identifier `KVX_SFR_CS`, and public masks such as `FE_ALL_EXCEPT` and `FE_RND_MASK`.

## Integration Points

The file is part of the KVX/Coolidge architecture libm fenv implementation selected by `kvx/Makefile.arch` when `UCLIBC_HAS_FENV=y`. KVX stores exception flags and rounding mode in the `$cs` control/status register and does not implement FP traps in this code path.

## Risks

Risks include misunderstanding KVX `wfxl` set/clear mask packing, masking invalid inputs instead of rejecting them where other architectures might fail, and assuming OS access to `$cs` is always available.

## Test and Build Signals

Useful signals are KVX cross-builds with fenv enabled, simulator or hardware fenv tests for `$cs` flag set/clear semantics, and conformance tests for exception flag APIs, environment save/restore, and rounding-mode APIs.
