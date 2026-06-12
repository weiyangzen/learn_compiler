# Research: sources/newlib-cygwin/libgloss/bfin/include/cplb.h

## Purpose

`cplb.h` defines the shared constants used by Blackfin CPLB initialization, cache enablement, cache invalidation, and replacement-manager routines. It names control-word bit positions, derived masks, default instruction/data CPLB flag combinations, replacement-manager return codes, event identifiers, and the fixed CPLB table size expected by the surrounding support code.

## Important APIs and Data Structures

This header exports macro constants rather than functions or structs:

- `CPLB_ENABLE_ICACHE_P`, `CPLB_ENABLE_DCACHE_P`, `CPLB_ENABLE_DCACHE2_P`, `CPLB_ENABLE_CPLBS_P`, `CPLB_ENABLE_ICPLBS_P`, `CPLB_ENABLE_DCPLBS_P`, `CPLB_SET_DCBS_P`, and `CPLB_INVALIDATE_B_P` define bit positions.
- `CPLB_ENABLE_ICACHE`, `CPLB_ENABLE_DCACHE`, `CPLB_ENABLE_DCACHE2`, `CPLB_ENABLE_CPLBS`, `CPLB_ENABLE_ICPLBS`, `CPLB_ENABLE_DCPLBS`, `CPLB_ENABLE_ANY_CPLBS`, and `CPLB_SET_DCBS` define masks for the global CPLB/cache control word.
- `CPLB_INVALIDATE_A` and `CPLB_INVALIDATE_B` define cache-invalidate selector values.
- `CPLB_RELOADED`, `CPLB_NO_UNLOCKED`, `CPLB_NO_ADDR_MATCH`, `CPLB_PROT_VIOL`, and `CPLB_NO_ACTION` describe replacement-manager results.
- `CPLB_DEF_CACHE_WT`, `CPLB_DEF_CACHE_WB`, `CPLB_CACHE_ENABLED`, `CPLB_ALL_ACCESS`, `CPLB_I_PAGE_MGMT`, `CPLB_D_PAGE_MGMT`, `CPLB_DNOCACHE`, `CPLB_DDOCACHE`, `CPLB_INOCACHE`, `CPLB_IDOCACHE`, `CPLB_DDOCACHE_WT`, and `CPLB_DDOCACHE_WB` combine lower-level CPLB flag bits into common policy presets.
- `CPLB_EVT_ICPLB_MISS`, `CPLB_EVT_DCPLB_MISS`, and `CPLB_EVT_DCPLB_WRITE` identify replacement-manager event types.
- `__CPLB_TABLE_SIZE` fixes table capacity at 16 entries.

## Control Flow

There is no runtime control flow. Preprocessor flow includes an include guard, inclusion of `sys/platform.h`, optional MISRA diagnostic suppression, and macro definitions. The derived masks are built from the bit-position macros and lower-level platform CPLB flag macros.

## Dependencies

The file depends on `sys/platform.h` for platform-specific CPLB flag definitions such as `CPLB_L1_CHBL`, `CPLB_WT`, `CPLB_DIRTY`, `CPLB_SUPV_WR`, `CPLB_USER_RD`, `CPLB_USER_WR`, `CPLB_LOCK`, and `CPLB_VALID`. It also assumes the surrounding assembly/C runtime uses the same bit layout for the `___cplb_ctrl` or `__cplb_ctrl` style control word and that the hardware exposes 16 instruction and 16 data CPLB slots.

## Integration Points

`cplb.h` is the policy and status vocabulary for `cplbtab.h` declarations and the underlying CPLB manager implementation. Startup code can pass combinations such as `CPLB_ENABLE_ICACHE | CPLB_ENABLE_DCACHE | CPLB_ENABLE_DCPLBS` into initialization routines, table definitions can use `CPLB_DDOCACHE` or `CPLB_IDOCACHE` as entry flags, and fault handlers can interpret manager return values and event constants consistently.

## Risks

The `CPLB_ENABLE_CPLBS` macro is explicitly marked deprecated but still participates in `CPLB_ENABLE_ANY_CPLBS`; new code may accidentally rely on legacy semantics. Policy macros are simple bitwise combinations and do not validate whether a region is safe to cache or writable. If `sys/platform.h` changes flag meanings or target selection, these presets can silently produce wrong hardware attributes. The fixed table size of 16 must stay aligned with hardware and with any external table definitions.

## Test and Build Signals

Build signals include successful inclusion after `sys/platform.h` and correct compilation of code using every policy macro. Unit-level compile assertions can verify specific derived masks if the platform flag values are stable. Runtime signals should come from CPLB initialization tests, instruction/data CPLB miss handling, cache-on/cache-off boot modes, cache invalidation paths using `CPLB_INVALIDATE_A` and `CPLB_INVALIDATE_B`, and write-protection fault paths that return the expected manager status codes.
