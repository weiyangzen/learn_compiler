# Research: sources/newlib-cygwin/libgloss/mips/boot/init_tlb_predef.S

## Purpose
Precomputed boot TLB initialization for builds that know CP0 Config values at compile time. It avoids runtime feature discovery by using macros from `predef.h` to emit only the invalidation path needed for the configured CPU.

## Important APIs/data structures
Exports `__init_tlb`. Important compile-time values include `HAVE_LPA`, `ENABLE_XPA`, `HAVE_HW_TLB_WALK`, `HAVE_SW_TLB_WALK`, `HAVE_EHINV_WALK`, `HAVE_NO_INV`, `MMU_SIZE`, and `FTLB_SETS`.

## Control flow
The routine optionally enables XPA, clears `PageMask` and `EntryLo` registers, then compiles in one of several invalidation strategies: a single hardware `tlbinvf`, a VTLB plus FTLB-set software walk, EHINV `tlbwi` over all entries, or legacy probe-and-write invalidation.

## Dependencies
Depends on `<mips/regdef.h>`, `<mips/cpu.h>`, `<mips/asm.h>`, and local `predef.h`. The build must define the CP0 config constants required by `predef.h`.

## Integration points
Used as a reset-time replacement for `init_tlb.S` in static/predefined boot configurations. It integrates with reset code that calls `__init_tlb` only when `HAVE_TLB` is true.

## Risks
The emitted code is only correct if predefined Config values match the actual CPU. Bad `MMU_SIZE` or FTLB set values can leave entries valid or write outside valid indices.

## Test/build signals
Compilation fails early when required Config constants are missing. Runtime validation should compare generated paths against target CP0 values and boot on the intended CPU model.
