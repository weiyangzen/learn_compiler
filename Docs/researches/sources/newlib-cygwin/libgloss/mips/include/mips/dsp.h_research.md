# Research: sources/newlib-cygwin/libgloss/mips/include/mips/dsp.h

## Purpose
Defines MIPS DSP ASE control-register bit masks and `rddsp`/`wrdsp` selector bits.

## Important APIs/data structures
Provides `DSPCTL_POS`, `SCOUNT`, carry, overflow, condition-code masks, individual overflow bits for accumulators and units, and `RWDSP_*` selector constants.

## Control flow
No executable control flow; this is a constants header.

## Dependencies
No includes.

## Integration points
Useful for code manipulating DSP control state, including DSP context save/restore and application DSP helpers.

## Risks
The include guard starts as `_MIPS_ASE_H_` but closes with a comment naming `_MIPS_DSP_H_`; the guard still works, but the mismatch can confuse maintenance.

## Test/build signals
Build validation is macro inclusion in DSP-enabled code. Runtime validation is reading/writing DSPControl fields and confirming masks decode expected hardware state.
