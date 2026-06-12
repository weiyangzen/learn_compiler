# Research: sources/valgrind/none/tests/ppc64/subnormal_test.c

## Purpose
`subnormal_test.c` checks vector floating-point handling of subnormal results under the PowerPC VSCR non-Java (`NJ`) bit. It runs a broad set of AltiVec/VMX floating-point instructions twice, first with VSCR[NJ] cleared so subnormal results are preserved, and then with VSCR[NJ] set so subnormal results are flushed to signed zero where the architecture requires it.

## Important APIs/data structures
The main test data is `arg_list[NUM_ARGS]`, a vector unsigned long table containing hand-picked 32-bit floating-point bit patterns packed into two 64-bit vector lanes. `union convert_t` allows each 32-bit element to be printed as either raw hex or float; `PRINT_HEX` is enabled. `print_vector_elements` extracts four 32-bit values from a vector and prints them in stable order.

The tested instructions include unary vector operations (`vcfsx`, `vcfux`, `vrfim`, `vrfin`, `vrfiz`, `vexptefp`, `vlogefp`, `vrefp`, `vrsqrtefp`), binary operations (`vaddfp`, `vsubfp`, `vmaxfp`, `vminfp`, `vcmpbfp`, `vcmpeqfp`, `vcmpgefp`, `vcmpgtfp`), and ternary operations (`vmaddfp`, `vnmsubfp`).

## Control flow
If `HAS_ISA_2_06` is defined, `main` saves the current VSCR with `mfvscr`. It writes zero to VSCR, prints the observed value, and calls `do_tests`. Then it writes a vector with the NJ bit position set for both endian cases, reads back VSCR, prints it, and calls `do_tests` again. At the end it restores the original VSCR. `do_tests` loops over all configured `srcA`, `srcB`, and `srcC` values, resets the destination to all ones before each operation, executes inline assembly, and prints raw results.

## Dependencies
The test depends on `<altivec.h>`, vector types, GNU inline assembly, ISA 2.06 feature gating, and endian-specific VSCR lane printing under `VGP_ppc64le_linux`. It uses `<malloc.h>` and `<string.h>`, though the core logic is stack/vector based.

## Integration points
The file is intended for Valgrind's ppc64 testsuite with a companion expected stderr file and generated stdout expectations. It exercises Valgrind/VEX modeling of VSCR[NJ] and VMX floating-point instruction results, especially around denormal flushing.

## Risks
The nested `14 x 14 x 14` ternary loops create very large output, so small formatting or operand-order changes have a large expected-file impact. VSCR is process-global floating/vector state; failing to restore it could affect later tests. The NJ bit setup uses a portable trick of setting both vector halves and relying on hardware clearing unused bits, which is subtle and should not be simplified casually.

## Test/build signals
On systems without ISA 2.06 support, the expected signal is `No ISA 2.06 support`. On supported systems, useful signals are successful VSCR read/write printouts and stable hex results for both NJ modes. Build failures usually mean missing AltiVec support or target mismatch; runtime differences point to VSCR modeling or vector FP translation changes.
