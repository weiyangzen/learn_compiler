# Research: sources/newlib-cygwin/libgloss/mips/include/mips/hal.h

## Purpose
Defines the MIPS HAL exception/context ABI used by libgloss startup, exception handling, UHI calls, DSP/FPU/MSA save areas, and RAM discovery.

## Important APIs/Data Structures
Key macros include `UHI_ABI`, `CTX_*` offsets, `DSPCTX_*`, `FP32CTX_*`, `FP64CTX_*`, `MSACTX_*`, `LINKCTX_TYPE_*`, and `FPCTX_SIZE()`. Key structures are `gpctx`, `linkctx`, `swapctx`, `dspctx`, `fpctx`, `msactx`, `fp32ctx`, `fp64ctx`, and `xpactx`. External APIs include `_dspctx_save/load`, `_fpctx_save/load`, `_msactx_save/load`, `_xpa_save`, `_mips_handle_exception`, `_get_ram_range`, `__uhi_indirect`, `__uhi_exception`, `__plog`, `__exit`, and `__uhi_assert`.

## Control Flow
The header maps ABI to `UHI_ABI`, defines assembler-visible offsets, then for C/C++ declares matching structures and helpers. `_linkctx_append` walks the linked context extension list until the tail and appends a new context block.

## Dependencies
Includes `<mips/asm.h>` and `<mips/m32c0.h>`, then `<stdint.h>` for C. It relies on ABI macros, `SZREG`, `SZPTR`, `reg_t`, `reg64_t`, status bit `SR_FR`, and MIPS16 compiler support for `_MIPS_HAL_NOMIPS16`.

## Integration Points
This is the central contract between assembly exception frames, C exception handlers, UHI syscall wrappers, and optional context save modules. `uhi_*` and `yamon_*` files include it for `struct gpctx` and `SYSCALL` call attributes.

## Risks
The C `struct gpctx` must match the `CTX_*` offsets exactly; drift breaks exception restore. The file contains a duplicated `badvaddr` field, making layout scrutiny important. Endian-sensitive FP/MSA access macros must match how context save assembly stores registers.

## Test/Build Signals
Important checks are ABI-specific compile tests for O32/N32/N64, assembler/C offset consistency tests, exception round trips, FPU/MSA context save/restore tests, and UHI exception forwarding builds.
