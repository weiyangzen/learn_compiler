# Research: sources/newlib-cygwin/include/nlm/external.h

## Purpose

`nlm/external.h` defines the target-sized external byte layouts for optional NLM auxiliary headers used by BFD. It covers version, copyright, extended message/shared-data, and custom headers.

## Important APIs/Data Structures

All type names are generated through `NlmNAME`/`nlmNAME`, producing 32-bit or 64-bit names based on `NLM_ARCH_SIZE`. `NlmNAME(External_Version_Header)` contains the `VeRsIoN#` stamp and six target-long fields. `NlmNAME(External_Copyright_Header)` contains the `CoPyRiGhT=` stamp and a one-byte message length followed by variable text. `NlmNAME(External_Extended_Header)` contains the `MeSsAgEs` stamp and many target-sized offsets, lengths, counts, initialization/exit addresses, product ID, and reserved fields. `NlmNAME(External_Custom_Header)` contains the `CuStHeAd` stamp, length, data offset/length, and customer data stamp such as `CyGnUsEx`.

## Control Flow

The header has no functions. NLM parsers read the fixed and variable headers first, then scan auxiliary headers by recognized stamp values. Each recognized stamp selects one of these external layouts; unrecognized stamps mark the end or require custom handling.

## Dependencies

It requires `nlm/common.h` macros for generated names and target field sizes. Consumers must use BFD byte-conversion helpers to read `unsigned char` arrays as target longs or addresses and must separately account for variable-length data after the copyright header.

## Integration Points

This header is the external-format counterpart to `nlm/internal.h` auxiliary structures. It is shared by NLM readers and writers that translate between on-disk byte fields and internal scalar fields.

## Risks

Auxiliary headers have no universal terminator other than failure to recognize a stamp, so scanning can desynchronize if lengths are wrong. The copyright header has a variable-length tail not represented as a fixed array in the struct. Target-size macros must match the NLM architecture or all offsets and lengths will be decoded incorrectly.

## Test/Build Signals

Build signals include successful preprocessing for 32-bit and 64-bit generated names. Runtime signals include recognizing the documented stamps, converting target-sized fields correctly, preserving custom headers, handling variable copyright text, and stopping auxiliary-header scans safely on unknown or truncated data.
