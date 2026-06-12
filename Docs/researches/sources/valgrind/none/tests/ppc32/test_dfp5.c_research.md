# Research: sources/valgrind/none/tests/ppc32/test_dfp5.c

## Purpose

`test_dfp5.c` tests PowerPC decimal floating-point significance and DPD/BCD conversion instructions. It covers `dtstsf`, `dtstsfq`, `ddedpd`, `ddedpdq`, `denbcd`, and `denbcdq` for long and quad decimal formats.

The active test logic is guarded by `HAS_DFP`; non-DFP builds print `HAS_DFP not detected.`.

## Important APIs/Data Structures

`dfp_val_t` overlays `_Decimal64`, `_Decimal128`, raw 64-bit storage, and endian-aware split 128-bit storage. It is used for both decimal and BCD/DPD bit patterns. `HWord_t` abstracts pointer-sized integer register values for ppc32 versus ppc64 compilation.

`_test_dtstsf` and `_test_dtstsfq` load an integer reference significance into an FPR using `lfiwax`, then execute the significance test into selected BF fields. `_test_ddedpd`/`_test_ddedpdq` decode DPD to BCD for `SP` values `0..3`. `_test_denbcd`/`_test_denbcdq` encode BCD to DPD for signedness values `S=0..1`.

`dfp64_vals` and `dfp128_vals` provide decimal source values. `bcd64_vals` and `bcd128_vals` are precomputed DPD-to-BCD results used as inputs for the inverse `denbcd` tests. `BF_vals` selects representative condition-register fields `0`, `1`, and `6`.

## Control Flow

`main()` iterates `all_tests`, running significance tests, DPD-to-BCD tests, and BCD-to-DPD tests.

`test_dfp_test_significance_ops()` iterates decimal input values, reference significance values `{0, 1, 2, 4, 6, 63}`, and BF values `{0, 1, 6}`. It clears FPSCR/CR/XER, invokes `dtstsf` or `dtstsfq`, extracts the selected CR nibble, and prints the result.

`test_dfp_ddedpd_ops()` iterates decimal source values and all four `SP` modes, invokes the decode wrapper via pointer-passed input, and prints raw BCD output.

`test_dfp_denbcd_ops()` chooses the BCD input table based on precision, iterates every BCD pattern and both signedness modes, invokes the encode wrapper, and prints the resulting decimal encoding. Comments explain that decoded values may be shifted by one hex digit to carry signedness information.

## Dependencies

The test depends on PowerPC DFP inline assembly, C decimal floating types, `lfiwax`, and fixed ABI expectations for decimal values in floating-point registers. It includes only standard integer and I/O headers.

The endian-aware 128-bit union layout depends on `VGP_ppc64le_linux` when compiling in a little-endian PPC64 environment.

## Integration Points

The test integrates with Valgrind's PPC none-test framework through deterministic stdout. It complements `test_dfp4.c` by testing significance predicates rather than class/group/exponent predicates, and it adds DPD/BCD conversion coverage not present in the other DFP files.

The BCD tables are a maintenance integration point: if the decimal source table changes, the precomputed BCD tables may also need to change to preserve inverse-operation coverage.

## Risks

The BCD arrays are hand-maintained expected input/result corpora. They can drift from `dfp64_vals`/`dfp128_vals` if those arrays are edited. The comments note duplicate decode results are omitted, so there is not a simple one-to-one mapping from DFP inputs to BCD entries.

The use of `lfiwax` to place `ref_sig` into an FPR depends on pointer-sized register setup and memory layout. Fixed inline assembly immediates restrict supported BF, SP, and S values to the explicit switch cases.

As in the other DFP tests, pointer-passing for 128-bit decimal values is an ABI workaround and should be preserved unless the compiler behavior is intentionally revisited.

## Test/Build Signals

Successful `HAS_DFP` runs print headings for significance, DPD-to-BCD, and BCD-to-DPD instruction groups. Useful signals are stable CR nibbles for all reference significance/BF combinations, four `SP` outputs for every DFP value in decode tests, and two `S` outputs for every BCD value in encode tests.

Non-DFP builds should compile the fallback and print `HAS_DFP not detected.`.
