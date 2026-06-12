# Research: sources/valgrind/none/tests/ppc64/test_isa_3_1_common.c

## Purpose
Implements the shared ISA 3.1 PPC64 test harness used by the `test_isa_3_1_*` executables. It parses instruction form strings, constructs deterministic input tables, initializes PPC64 GPR/FPR/VR/VSX/ACC state, manages result buffers, formats special numeric outputs, and prints register or memory results in expected-output-friendly form.

## Important APIs/Data Structures
- Global register and iterator state: `vrt`, `vra`, `vrb`, `vrc`, `vrm`, `vec_xs`, `vec_xt`, `a_iters`, `b_iters`, `c_iters`, `m_iters`, `vrai`, `vrbi`, `vrci`, and `vrmi`.
- Form flags: `has_ra`, `has_rt`, `has_vrt`, `has_xt`, `has_frt`, `uses_CRBIT`, `uses_RC`, `uses_acc`, `uses_buffer`, `uses_load_buffer`, `uses_store_buffer`, `instruction_is_relative`, and output mask booleans.
- Setup APIs: `identify_form_components`, `identify_instruction_by_func_name`, `generic_prologue`, `build_vsx_table`, `build_args_table`, `build_float_vsx_tables`, `set_up_iterators`, `initialize_target_registers`, and `initialize_source_registers`.
- Output APIs: `print_register_header`, `print_register_footer`, `print_result_buffer`, `print_pcrelative_write_target`, `dump_vsxargs`, `dump_float_vsx_tables`, and special SP/DP/bfloat16/DFP printers.
- Buffer and PC-relative helpers: `initialize_buffer`, `dump_changed_buffer`, `init_pcrelative_write_target`, and `pcrelative_buff_addr`.

## Control Flow
Each concrete ISA 3.1 test file calls the table builders during `main`, then calls `identify_form_components` and `set_up_iterators` for each table entry. The common code derives operand classes from the form string and instruction name, selects input table ranges, initializes registers and buffers for the current iteration, then later prints only the relevant inputs and outputs. Special cases handle divide/modulo source selection, PC-relative `R=1` forms, accumulator instructions, DFP128 inputs/outputs, bfloat16 lanes, estimated floating-point values, and undefined lanes.

## Dependencies
- Compiled only under `HAS_ISA_3_1`.
- Includes `isa_3_1_register_defines.h` and `isa_3_1_helpers.h` for PPC64 register bindings, instruction macros, debug flags, and type declarations.
- Includes `tests/malloc.h` for `memalign` and standard C headers for allocation, strings, booleans, and integer types.
- Assumes PPC64 AltiVec/VSX C extensions and register-name support from the compiler.

## Integration Points
- This is the central dependency for `test_isa_3_1_Misc.c`, `RT.c`, `VRT.c`, `XT.c`, `R1_RT.c`, and `R1_XT.c`.
- The `test_list_t` `form` and `mask` fields in each concrete file are interpreted here, so table metadata is part of the harness ABI.
- Expected-output stability depends on these printers suppressing irrelevant registers and normalizing special values such as NaNs, infinities, estimates, DFP encodings, and PC-relative addresses.
- The buffer helpers expose load/store effects to Valgrind regression output without requiring each test file to implement memory diffing.

## Risks
- The form parser relies on substring checks, so ambiguous or misspelled form tokens can silently set the wrong flags.
- Many globals are reused across instructions; a missing reset in setup can create order-dependent output.
- Formatting changes have broad blast radius because every ISA 3.1 expected-output file depends on this code.
- Architecture-specific behavior such as endian layout, CR/FPSCR numbering, accumulator transfer, and DFP decoding must remain aligned with PPC64 semantics and Valgrind's model.

## Test/Build Signals
- This file is not a standalone executable; it is validated by compiling and running the ISA 3.1 test programs that include/link it.
- Good signals are successful runs of the concrete `.vgtest` files and unchanged `.stdout.exp`/`.stderr.exp` comparisons.
- Table dump options (`-d`) and verbosity flags from callers can expose iterator tables and raw values for triage.
