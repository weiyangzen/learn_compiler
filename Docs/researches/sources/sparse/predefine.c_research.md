# Research: sources/sparse/predefine.c

## Purpose
`predefine.c` emits compiler, language, target, ABI, type-width, endian, optimization, and OS predefined macros for Sparse's preprocessor.

## Important APIs/Data Structures
- Public API: `void predefined_macros(void)`.
- Helper flag bits (`PTYPE_SIZEOF`, `PTYPE_T`, `PTYPE_MAX`, `PTYPE_MIN`, `PTYPE_WIDTH`, `PTYPE_TYPE`) control which macro families are emitted for a type.
- Helper functions generate `__SIZEOF_*__`, `__*_WIDTH__`, `__*_MAX__`, `__*_MIN__`, and `__*_TYPE__` macros.

## Control Flow
`predefined_macros()` emits baseline checker/GCC/STDC macros, then branches on selected C standard, hosted mode, character signedness, target integer and floating type sizes, int128 support, endian setting, optimization flags, ABI model, PIC/PIE mode, architecture target hook, and OS enum. Some definitions are direct `predefine()` calls; others are synthetic preprocessor buffer lines for weak defines or attribute aliases.

## Dependencies
Includes `lib.h`, `machine.h`, and `symbol.h`. It reads option/target globals such as `gcc_major`, `standard`, `fhosted`, `arch_big_endian`, `arch_m64`, `arch_os`, `fpic`, `fpie`, and `arch_target`, and uses type globals like `int_ctype`, `size_t_ctype`, and `uintptr_ctype`.

## Integration Points
- Feeds `pre-process.c` through `predefine()` and `add_pre_buffer()`.
- Depends on target configuration and machine type setup having run before macro emission.
- Provides compiler compatibility macros consumed by parsed source and system headers.

## Risks
- Macro values must match configured target type sizes; stale target setup produces incorrect preprocessing.
- Weak versus strong definitions affect whether user or command-line definitions can override emitted macros.
- OS-specific compatibility aliases inject attribute syntax, so parser support for those attributes must remain aligned.

## Test/Build Signals
- Tests should inspect predefined output across standards, endian modes, ABI models, OS targets, PIC/PIE, and int128 support.
- Build signals include missing type globals or target hook fields.
