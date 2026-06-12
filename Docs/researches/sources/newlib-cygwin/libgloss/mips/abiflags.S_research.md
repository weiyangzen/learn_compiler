# Research: sources/newlib-cygwin/libgloss/mips/abiflags.S

## Purpose
Defines constants and structure offsets for MIPS ABI flags metadata.

## Important APIs/Data Structures
Defines register-size constants, ASE masks, ISA extension IDs, GNU FP/MSA ABI values, and `.struct` offsets for ABI flags fields such as version, ISA level/revision, register sizes, FP ABI, ISA extension, ASEs, and flags words.

## Control Flow
Header-like assembly definitions only; no executable code.

## Dependencies
Depends on GNU assembler `.struct` support and the MIPS ABI flags specification.

## Integration Points
Included by assembly code that emits `.MIPS.abiflags` or interprets ABI flag layout.

## Risks
Incorrect offsets or constants create metadata incompatible with linkers/loaders. Values must track binutils ABI definitions.

## Test/Build Signals
Objects using these definitions should assemble and produce ABI flag sections recognized by MIPS tools.
