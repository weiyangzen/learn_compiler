# Research: sources/valgrind/none/tests/ppc32/test_dfp2.c

## Purpose

`test_dfp2.c` tests PowerPC decimal floating-point conversion and shift instructions. It covers DFP format conversions, integer/decimal conversions, decimal shift-left and shift-right variants, and `dcffix`/`dcffixq` conversion from signed 64-bit integer inputs.

The file is guarded by `HAS_DFP`. It additionally detects VSX hardware support through the ELF auxiliary vector because one instruction, `dcffix`, is only expected on POWER7-or-newer processors.

## Important APIs/Data Structures

The test uses fixed floating-point register globals `f14` through `f19`, mirroring the other DFP tests. `SET_FPSCR_ZERO`, `GET_FPSCR`, and `SET_FPSCR_DRN` manage FPSCR state. `SH_0`, `SH_1`, `SH_2`, and `SH_3` define the immediate shift values exercised by `dscri`, `dscli`, `dscriq`, and `dscliq`.

`__auxv_find()`, `fetch_at_hwcap()`, and `get_vsx()` scan `envp` and the process auxiliary vector for `AT_HWCAP`, testing `PPC_FEATURE_HAS_VSX` to infer POWER7 capability.

`dfp64_vals`, `dfp128_vals`, and `int64_vals` provide raw inputs. `dfp_test_args_t` holds decimal input indexes and shift/immediate indexes. `dfp_test_t` binds each instruction wrapper to its argument table, precision, operation description, and CR support flag.

## Control Flow

`main()` stores `envp` in `my_envp`, computes `has_vsx`, and then walks `all_tests`. Each test category accepts the `has_vsx` integer even when it does not use it.

`test_dfp_one_arg_ops()` loops over conversion wrappers (`dctdp`, `drsp`, `dctfix`, `dctqpq`, `dctfixq`, `drdpq`). For every instruction, it iterates all eight decimal rounding modes, loads long or quad raw decimal inputs, invokes the wrapper, and prints raw results.

`test_dfp_two_arg_ops()` covers decimal shift instructions. It iterates rounding modes, source values, and selected immediate shifts, then prints either a 64-bit or 128-bit raw result.

`test_dcffix_dcffixq()` runs signed integer to decimal conversion cases from `int64_vals`. It skips `dcffix` when `has_vsx` is false, but still runs `dcffixq`, matching the source comment's POWER7 distinction.

## Dependencies

The file includes standard C headers plus `<elf.h>` and `<link.h>` for `ElfW(auxv_t)`, `AT_HWCAP`, and auxiliary vector traversal. It requires PowerPC inline assembly and DFP-capable assembler mnemonics.

The runtime VSX check assumes the program receives a conventional `envp` followed by an ELF auxiliary vector. That is normal for Linux process startup but is not a portable C contract.

## Integration Points

The source integrates with Valgrind's PPC32 none-tests by producing expected textual traces for each conversion or shift. It also serves as an architecture feature gate for `dcffix`, avoiding illegal-instruction failures on older hardware.

Instruction coverage is table-driven: wrappers are grouped into `dfp_one_arg_tests`, `dfp_two_arg_tests`, and `dfp_dcffix_dcffixq_tests`. Adding or removing coverage should be done through those tables and the matching wrapper signatures.

## Risks

There is a notable output-branching risk in `test_dfp_two_arg_ops()` and `test_dcffix_dcffixq()`: the code uses `if (test_group.precision)` even though `LONG_TEST` is `0` and `QUAD_TEST` is `1`. This means the print formatting branches are inverted relative to the nearby one-arg driver, which uses explicit `== LONG_TEST`. If this is intentional, it is non-obvious; if accidental, expected-output baselines may already encode it.

The file uses fixed registers and raw aliasing through `double`, so compiler flags, ABI, and optimization choices matter. Quad decimal values assume paired floating-point registers. The auxiliary-vector scanner is Linux-specific and depends on `my_envp` being initialized before `get_vsx()`.

## Test/Build Signals

With `HAS_DFP`, successful execution prints headings for format conversion, shift, and `DCFFIX`/`DCFFIXQ` instruction groups. On non-DFP builds it prints `HAS_DFP not detected.`.

A good hardware-gating signal is that `dcffix` rows appear only when `get_vsx()` detects the VSX HWCAP bit. Stable output across all eight rounding modes is the key behavioral signal for conversion and shift tests.
