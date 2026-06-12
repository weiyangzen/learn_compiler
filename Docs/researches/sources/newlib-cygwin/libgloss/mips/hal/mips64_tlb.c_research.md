# Research: sources/newlib-cygwin/libgloss/mips/hal/mips64_tlb.c

## Purpose
MIPS64-specific C-callable helpers for writing, probing, reading, and invalidating individual TLB entries.

## Important APIs/data structures
Exports `m64_tlbwi2`, `m64_tlbwr2`, `m64_tlbrwr2`, `m64_tlbri2`, `m64_tlbprobe2`, and `m64_tlbinval`. Uses 64-bit TLB types `tlbhi64_t`, `tlblo64_t`, and `unsigned long long` masks.

## Control flow
Write helpers load EntryHi/Lo/PageMask/Index then issue `tlbwi` or `tlbwr` with hazard barriers. Probe helpers save EntryHi, run `tlbp`, optionally read the matching entry, and restore EntryHi. Invalidation probes the target, clears Lo registers, then either uses EHINV or searches for an unused EntryHi before overwriting the matching entry.

## Dependencies
Depends on `cache.h`, `<mips/hal.h>`, CP0 accessors, and TLB instructions.

## Integration points
Complements generic `mips_tlb.c`, whose full-TLB size and invalidate functions are aliased for MIPS64 use.

## Risks
Caller-provided masks and EntryHi values must be valid for the target MMU. Invalidation fallback assumes it can find a nonmatching KSEG0-based EntryHi.

## Test/build signals
Run on a MIPS64 TLB target and verify probe/read/write/invalidate for mapped and unmapped entries with hazard-sensitive tests.
