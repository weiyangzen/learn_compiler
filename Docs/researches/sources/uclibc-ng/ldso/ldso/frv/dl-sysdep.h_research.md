# Research: sources/uclibc-ng/ldso/ldso/frv/dl-sysdep.h

## Purpose
Defines FR-V FDPIC loader ABI policy, ELF identity, register-count checks, early stderr behavior, and generic FDPIC integration.

## Important APIs/Data Structures
Defines `ELF_MACHINE_PLTREL_OVERLAP`, `DL_NO_COPY_RELOCS`, `MAGIC1`, `ELF_TARGET`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `SEND_EARLY_STDERR`, `DL_CHECK_REG_COUNT`, `DL_CHECK_LIB_TYPE`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
During loading, `DL_CHECK_LIB_TYPE` accepts only FR-V FDPIC independently relocatable shared libraries and validates GPR/FPR count flags against the loader build. Early stderr forces strings into data to avoid pre-relocation GPREL use.

## Dependencies
Depends on FR-V ELF flags, compiler register-count macros, `_dl_linux_resolve`, and the generic FDPIC sysdep header.

## Integration Points
Specializes common loader object validation, relocation bootstrap, and FDPIC load-address handling for FR-V.

## Risks
Register-count mismatch closes the file but the macro does not immediately return after that diagnostic path, which deserves attention in callers. Non-FDPIC libraries are rejected.

## Test/Build Signals
Build requires FR-V ELF flag constants. Runtime validation includes rejection of incompatible register-count DSOs and successful loading of valid FDPIC libraries.
