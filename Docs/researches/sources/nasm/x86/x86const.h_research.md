# Research: sources/nasm/x86/x86const.h

## Purpose
This header defines small x86-specific constants shared by generated or handwritten instruction code.

## Important APIs/Data Structures
It contains include guards and `enum dfv_mask` with bit values `DFV_CF`, `DFV_ZF`, `DFV_SF`, and `DFV_OF` for CCMPcc and CTESTcc DFV bits.

## Control Flow
There is no runtime control flow; this is a declaration-only C header.

## Dependencies
It depends only on C enum syntax and consumers that include `x86const.h`.

## Integration Points
The DFV mask constants integrate with x86 instruction encoding/decoding logic that needs to represent default flag values for conditional compare/test instructions.

## Risks
Changing bit assignments would break encoded DFV semantics. Adding flags requires checking every consumer that assumes a four-bit mask.

## Test/Build Signals
Build success for C files including this header is the basic signal; instruction tests for CCMPcc/CTESTcc DFV encodings are the behavioral signal.
