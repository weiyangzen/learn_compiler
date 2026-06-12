# Research: sources/uclibc-ng/ldso/ldso/bfin/dl-sysdep.h

## Purpose
Defines Blackfin loader ABI policy: FDPIC-only library acceptance, GOT initialization, relocation model, early stderr handling, and mapping hooks.

## Important APIs/Data Structures
Defines `MAGIC1 as EM_BLACKFIN`, `ELF_TARGET`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `ELF_MACHINE_PLTREL_OVERLAP`, `DL_NO_COPY_RELOCS`, `SEND_EARLY_STDERR`, `DL_CHECK_LIB_TYPE`, `DL_IS_SPECIAL_SEGMENT`, `and DL_MAP_SEGMENT. It includes generic FDPIC sysdep support under __BFIN_FDPIC__`.

## Control Flow
During loading, `DL_CHECK_LIB_TYPE` accepts only FDPIC, non-PIC Blackfin shared libraries. Mapping control is delegated to Blackfin SRAM-aware inline helpers. Bootstrap early stderr computes string addresses without relying on fully relocated data.

## Dependencies
Depends on Blackfin ELF flags `EF_BFIN_FDPIC and EF_BFIN_PIC`, `FDPIC load-address machinery`, `_dl_linux_resolve`, `and the common loader macros in ldso.h`.

## Integration Points
Included by architecture-neutral loader files to specialize object validation, startup relocation behavior, special segment mapping, and load-address arithmetic.

## Risks
Non-FDPIC libraries are rejected. Register/GOT assumptions in `SEND_EARLY_STDERR` are fragile because they run before normal relocation is complete.

## Test/Build Signals
Build should define Blackfin FDPIC flags and relocation constants. Runtime validation includes rejecting incompatible shared objects and loading SRAM-backed FDPIC DSOs.
