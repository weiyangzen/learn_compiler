# Research: sources/valgrind/none/tests/ppc64/test_isa_3_1_R1_XT.c

## Purpose
Validates ISA 3.1 `R=1` PC-relative floating-point and VSX load/store forms whose visible targets or sources are FPR, VSR, XT, XS, and paired VSX registers. It covers `plfd`, `plfs`, `plxsd`, `plxssp`, `plxv`, `pstfd`, `pstfs`, `pstxsd`, `pstxssp`, `pstxv`, and `pstxvp`.

## Important APIs/Data Structures
- `test_*_R1` wrappers issue one inline assembly instruction each, with displacements chosen around 0, 4, 8, 16, 32, and 64 bytes.
- `testgroup_generic` records the wrapper, display name, operand form, and optional output masks. Double-precision masks (`0b00110000`) and single-precision masks (`0b00001111`) direct special float printing.
- `testfunction_generic` initializes the PC-relative target buffer, forces `vec_xa` seed values for some output stability, executes each wrapper, and prints both register state and PC-relative write effects.
- Global `current_test` communicates the active mask/form to the helper implementation.

## Control Flow
`main` performs the common ISA 3.1 option parsing and table initialization. `do_tests` marks `_R1` instructions with `identify_instruction_by_func_name`, then dispatches each table entry. The per-instruction loop sets up iterators, target/source registers, known `vec_xa` contents, prints the instruction name and inputs, optionally executes under signal recovery, then prints register footer, changed result buffer, and PC-relative write target.

## Dependencies
- Gated by `HAS_ISA_3_1`; otherwise it emits `NO ISA 3.1 SUPPORT`.
- Depends on `isa_3_1_helpers.h` and `test_isa_3_1_common.c` for FPR/VSR declarations, `PAD_ORI`, relative-buffer helpers, output masks, and special SP/DP formatting.
- Requires assembler support for prefixed floating-point and VSX PC-relative mnemonics, plus AltiVec/VSX C vector types.
- Uses standard headers for allocation, CLI parsing, signals, and `setjmp`.

## Integration Points
- Works with the same expected-output infrastructure as other Valgrind PPC64 tests and uses the common `test_list_t` form grammar.
- The output mask entries integrate with shared `special_print_sp_value`, `special_print_dp_value`, `print_frt`, `print_vrt`, and `print_xt` helpers.
- PC-relative stores integrate with `init_pcrelative_write_target` and `print_pcrelative_write_target`, so memory-side effects are visible without embedding raw addresses.

## Risks
- The function prints `instruction_name` twice before the header, which appears intentional or legacy in expected output but is easy to break if "cleaned up".
- PC-relative expected output can drift if code/data placement or `TEXT_BSS_DELTA` assumptions change.
- Fixed FPR/VSR numbers in inline assembly require compatible ABI and compiler behavior.
- Output masks must match the actual lane semantics; a wrong mask can make a valid instruction look like a formatting failure.

## Test/Build Signals
- Successful ISA 3.1 runs emit per-instruction result lines and finish with `All done. Tested ... different instruction groups`.
- Unsupported builds return zero after `NO ISA 3.1 SUPPORT`.
- Sibling `.vgtest` and expected-output files define the regression signal; the source comment gives the intended 64-bit GCC flags.
