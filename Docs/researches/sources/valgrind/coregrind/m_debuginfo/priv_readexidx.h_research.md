# Research: sources/valgrind/coregrind/m_debuginfo/priv_readexidx.h

## Purpose

`priv_readexidx.h` declares the ARM 32-bit `.ARM.exidx` unwind reader. It gives the debuginfo subsystem a way to convert compact ARM exception-index unwind data into Valgrind's internal CFI-like storage.

## Important APIs/data structures

- `ML_(read_exidx)` mutates a `DebugInfo` using raw `.ARM.exidx` and `.ARM.extab` images and sizes.
- `text_last_svma` identifies the static end of text for range construction.
- `text_bias` converts static VMAs from the unwind tables to actual runtime addresses.
- Inputs are raw `UChar*` buffers rather than `DiSlice`, which distinguishes this interface from the DWARF readers.

## Control flow

The object-format reader discovers ARM EXIDX/EXTAB sections, loads their bytes, and calls `ML_(read_exidx)`. The implementation is expected to walk EXIDX entries, decode inline or table-backed unwind instructions, translate them into `DiCfSI_m` records, and add those records to the supplied `DebugInfo`.

## Dependencies

This header depends on `pub_core_debuginfo.h` for `DebugInfo` and core types. Its implementation must align with the CFI data model in `priv_storage.h`, especially ARM-specific `DiCfSI_m` fields and `CFIC_ARM_*`/`CFIR_*` encodings.

## Integration points

`priv_readelf.h` is the likely caller after it finds `.ARM.exidx` and `.ARM.extab` in an ELF object. The output participates in the same CFI search and stack-unwinding paths as DWARF CFI from `readdwarf.c`. It also relies on `DebugInfo` section fields for ARM EXIDX/EXTAB address and bias metadata.

## Risks

- This is ARM32-specific; calling it on other architectures or with non-EXIDX data would produce invalid unwind information.
- EXIDX entries can reference EXTAB data or use compact inline encodings; malformed offsets and sentinel records must be handled carefully.
- Bias conversion is critical: EXIDX describes static text addresses, while Valgrind unwinds actual mapped addresses.
- Overlap with DWARF CFI must be canonicalized so searches see non-overlapping ranges.

## Test/build signals

Good signals include ARM Linux builds, stack unwinding through ARM binaries with only EXIDX unwind data, binaries with mixed inline and EXTAB-backed entries, malformed/truncated EXIDX tests, and canonical CFI tables that pass overlap and range invariants.
