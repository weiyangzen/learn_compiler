# Research: sources/newlib-cygwin/include/nlm/alpha-ext.h

## Purpose

`nlm/alpha-ext.h` defines Alpha-specific external NetWare Loadable Module structures for BFD, including the Alpha prefix header, Alpha relocation record, relocation bit masks, and the Alpha fixed NLM header layout.

## Important APIs/Data Structures

`struct nlm32_alpha_external_prefix_header` contains the Alpha NLM magic, format value, prefix size, and padding. `struct nlm32_alpha_external_reloc` stores `r_vaddr`, `r_symndx`, and packed `r_bits` fields. Relocation masks such as `RELOC_BITS0_TYPE_LITTLE`, `RELOC_BITS1_EXTERN_LITTLE`, `RELOC_BITS1_OFFSET_LITTLE`, and `RELOC_BITS3_SIZE_LITTLE` define little-endian extraction of relocation type, external bit, offset, reserved bits, and size. `Nlm32_alpha_External_Fixed_Header` defines the Alpha external fixed header with explicit padding after `moduleName`.

## Control Flow

There is no executable code. An Alpha NLM reader first validates the prefix header using the common Alpha magic, then reads the fixed header and relocation records. Relocation handling unpacks `r_bits` through the masks and shift constants before mapping to Alpha relocation semantics.

## Dependencies

This header depends on common NLM constants such as `NLM32_ALPHA_MAGIC` from `nlm/common.h` and on BFD byte-conversion code to interpret the byte-array fields. It is specific to 32-bit NLM external layouts.

## Integration Points

It integrates Alpha NLM support with generic NLM parsing in BFD. The fixed header mirrors the generic NLM fixed fields but includes Alpha-specific padding and prefix/relocation metadata.

## Risks

The relocation bit masks are little-endian-specific; using them on the wrong byte order would decode invalid relocation types and sizes. The prefix format allows future fields, so readers should honor the size field rather than assuming no extension. Fixed-header padding must match the external ABI exactly.

## Test/Build Signals

Build signals include successful compilation with `nlm/common.h` definitions in scope. Runtime signals include validating Alpha prefix magic, decoding fixed-header offsets and counts, unpacking relocation fields correctly, and rejecting records with nonzero reserved bits or truncated prefix/header data.
