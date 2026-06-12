# Research: sources/valgrind/none/tests/ppc64/test_dfp2.c

## Purpose
`test_dfp2.c` covers DFP format-conversion and significand-shift instructions. It tests conversions between DFP widths and integer encodings, shifts of DFP significands, and `dcffix`/`dcffixq` conversion from signed 64-bit integer inputs, with all decimal rounding modes.

## Important APIs/data structures
Instruction wrappers include `_test_dscri`, `_test_dscli`, `_test_dctdp`, `_test_drsp`, `_test_dctfix`, `_test_dcffix`, `_test_dscriq`, `_test_dscliq`, `_test_dctqpq`, `_test_dctfixq`, `_test_drdpq`, and `_test_dcffixq`. Shift wrappers switch on immediate values `0`, `1`, `15`, and `63` because the immediate must be a compile-time constant in inline assembly.

The file uses fixed FPR register variables, DFP operand tables, an `int64_vals` table, and `dfp_test_t` descriptors for one-arg, two-arg, and integer-conversion groups. `get_vsx` scans the ELF auxiliary vector for `PPC_FEATURE_HAS_VSX` to infer POWER7-or-newer support for `dcffix`.

## Control flow
`main` records `envp`, detects VSX, and runs all test groups under `HAS_DFP`. `set_rounding_mode` edits FPSCR decimal rounding bits. `test_dfp_one_arg_ops` runs conversion instructions for each rounding mode and selected DFP values. `test_dfp_two_arg_ops` runs DFP shift instructions for each rounding mode, operand, and immediate shift amount. `test_dcffix_dcffixq` runs signed-integer to DFP conversions and skips `dcffix` when VSX is absent.

## Dependencies
The source depends on DFP assembler support, fixed ppc FPR register variables, GNU inline assembly, Linux ELF auxiliary vector layout, and `<elf.h>/<link.h>`. It assumes `envp` is followed by auxv in process startup memory, which is normal for Linux but intentionally low-level.

## Integration points
The file integrates with Valgrind DFP instruction coverage after arithmetic tests. It checks both ISA translation and feature-aware skipping for POWER7-only `dcffix`. The companion expected output encodes raw result words for every rounding mode and input.

## Risks
The auxv scanner is manual and depends on `my_envp` being set before `get_vsx`. The code has dense precision branching, and one print branch in `test_dfp_two_arg_ops` uses the precision enum directly; changes should verify long/quad formatting carefully. All shift immediates are hard-coded cases; adding a new shift amount requires adding an assembly case, not only a table value.

## Test/build signals
Unsupported builds print `HAS_DFP not detected.`. Supported runs print headings for format conversion, shift instructions, and DCFFIX/DCFFIXQ. A skip of `dcffix` on non-VSX hardware is expected. Build errors identify missing DFP or auxv support; output changes indicate conversion, rounding, or immediate-shift translation differences.
