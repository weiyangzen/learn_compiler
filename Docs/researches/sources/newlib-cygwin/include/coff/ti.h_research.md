# Research: sources/newlib-cygwin/include/coff/ti.h

## Purpose
`coff/ti.h` is the shared TI COFF format contract used by target-specific TI DSP headers. It defines external file, optional, section, line, symbol, auxiliary, and relocation records for TI COFF0/COFF1/COFF2 and adapts them to BFD's internal COFF model.

## Important APIs/Data Structures
Key structures are `external_filehdr`, `AOUTHDR`, `external_scnhdr_v01`, `external_scnhdr`, `external_lineno`, `external_syment`, `external_auxent`, `external_reloc_v0`, and `external_reloc`. Important macros include `TICOFF0MAGIC`, `TICOFF1MAGIC`, `TICOFF2MAGIC`, `COFF0_P`, `COFF2_P`, `COFF_ENCODE_ALIGNMENT`, `COFF_DECODE_ALIGNMENT`, `GET_SCNHDR_*`, `PUT_SCNHDR_*`, `GET_SCN_SCNLEN`, and `PUT_SCN_SCNLEN`.

## Control Flow
This header has no runtime functions, but BFD COFF readers and writers invoke its adjustment macros during swap-in and swap-out. Those macros branch on COFF version to read different field widths and offsets, convert TI target bytes to BFD octets, and preserve TI page/alignment data.

## Dependencies
Consumers must define `TI_TARGET_ID`, `TICOFF_TARGET_ARCH`, and `OCTETS_PER_BYTE_POWER` before inclusion. The macros assume BFD helpers such as `H_GET_16`, `H_PUT_32`, `bfd_octets_per_byte`, `coff_section_from_bfd_index`, `C_MOS`, `C_MOU`, and optional target page macros.

## Integration Points
`tic4x.h` and `tic54x.h` customize this file. It integrates with `coffcode.h`, `coffswap.h`, BFD architecture selection, symbol storage classes, relocation howtos, and section metadata.

## Risks
Version-dependent pointer offsets are fragile, especially in the non-GNU macro paths. Incorrect `OCTETS_PER_BYTE_POWER` or page handling corrupts sizes and addresses. `COFF_ADJUST_SYM_OUT_POST` mutates `src->n_value` while masking page bits, so callers must not depend on the original value after output adjustment.

## Test/Build Signals
Build coverage should compile TI COFF BFD targets and exercise object read/write round trips for COFF0, COFF1, and COFF2. Useful behavioral checks include section alignment flags, section sizes on non-8-bit-byte targets, external symbol page bits, and relocation table sizes.
