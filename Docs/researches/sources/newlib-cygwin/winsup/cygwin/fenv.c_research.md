# Research: sources/newlib-cygwin/winsup/cygwin/fenv.c

## Purpose

`fenv.c` is a compatibility stub for historical Cygwin floating-point environment startup behavior. It provides `_feinitialise` as a no-op entry point for applications built during a period when `crt0.o` called that symbol, and on AArch64 exports `_fe_nomask_env` as a null pointer because the symbol exists in `cygwin.din` but is unused there.

## Important APIs/Data Structures

- `_feinitialise(void)` is a no-op function kept for binary/source compatibility.
- On `__aarch64__`, `const fenv_t *_fe_nomask_env = NULL` is exported.
- `<fenv.h>` and `<stddef.h>` are included only for AArch64.

## Control Flow

There is no runtime control flow beyond entering and returning from `_feinitialise`. The AArch64 block only defines data.

## Dependencies

- Historical startup objects expected `_feinitialise`.
- AArch64 export lists expect `_fe_nomask_env`.
- Standard `fenv_t` type is needed for the AArch64 symbol declaration.

## Integration Points

- Main CRT startup code from older application builds may call `_feinitialise`.
- Dynamic symbol/export compatibility may require `_fe_nomask_env` even though the code documents it as unused for AArch64.

## Risks

- Removing either compatibility symbol can break old binaries or export-table expectations.
- Because `_feinitialise` is intentionally empty, any caller expecting active floating-point environment setup will not get it here.

## Test/Build Signals

- Build tests should verify the file compiles for non-AArch64 with only `_feinitialise`.
- AArch64 builds should verify that `_fe_nomask_env` has the expected type and null value.
- ABI tests should verify both symbols remain exported where required.
