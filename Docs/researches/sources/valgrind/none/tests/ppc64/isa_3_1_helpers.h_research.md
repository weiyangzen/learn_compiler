# Research: sources/valgrind/none/tests/ppc64/isa_3_1_helpers.h

## Purpose

`isa_3_1_helpers.h` declares the shared state, callback types, debug controls, setup routines, and register/FPSCR/CR helper macros used by the ISA 3.1 ppc64 instruction tests. It centralizes the test harness contract for ISA 3.1 source files that generate inputs, initialize architectural state, run one instruction, and print result buffers.

## Important APIs and Data Structures

- External iterator globals include `a_iters`, `b_iters`, `c_iters`, `m_iters`, register-index values such as `vrai`, and range controls such as `a_start`, `a_limit`, and increment values.
- Vector and scalar register-state globals include `vrt`, `vra`, `vrb`, `vrc`, `vrm`, `vec_xs`, `vec_xt`, and `dcmx`.
- `test_func_t` is a `void (*)(void)` instruction-test function pointer.
- `struct test_list_t` associates a test function with its instruction name, form string, and a mask field for precision indicators.
- `test_group_t` is the group-runner callback signature used to invoke named tests by form.
- Debug/control globals include `setup_only`, `verbose`, `prefix_override`, `vrm_override`, `mc_override`, `enable_setjmp`, and `dump_tables`.
- Helper prototypes cover form identification, pcrelative target setup/printing, VSX argument dumps, prologue/setup, table construction, register-header/footer printing, target/source register initialization, buffer initialization, and result printing.
- Macros such as `SET_CR`, `GET_CR`, `SET_XER`, `GET_XER`, `SET_FPSCR_ZERO`, and `GET_FPSCR` wrap ppc64 inline assembly for architectural state.

## Control Flow

This header does not execute code itself; it defines the contract used by ISA 3.1 tests. A typical test flow initializes form metadata, builds argument tables, sets iterator ranges, initializes source and target registers, optionally emits debug tables, runs instruction-specific functions, captures CR/XER/FPSCR or result buffers, and prints the formatted result. The `CHECK_OVERRIDES` macro participates inside iteration loops by skipping VRM or prefixed-instruction cases according to runtime override flags.

## Dependencies

The header includes `isa_3_1_register_defines.h` for fixed register-variable bindings. It assumes ppc64 inline assembly syntax, vector types, standard C string comparison for `CHECK_OVERRIDES`, and global definitions supplied by the common ISA 3.1 implementation file and individual test files. `TEXT_BSS_DELTA` and `RELOC_BUFFER_SIZE` depend on the fixed section layout established by the R1 test linker flags in `Makefile.am`.

## Integration Points

`Makefile.am` lists this header in `noinst_HEADERS` and compiles multiple ISA 3.1 tests with shared common sources and `-mcpu=power10` when ISA 3.1 is available. The header is the main integration surface between instruction-specific test files and shared setup/printing logic. Its pc-relative helpers integrate with tests that rely on known `.text` and `.bss` offsets.

## Risks

Global shared state makes the harness sensitive to initialization order and stale iterator/register values between tests. Inline assembly macros clobber specific architectural registers and condition fields; incorrect constraints could corrupt compiler-managed state. The override macro assumes an `instruction_name` variable is in scope. Fixed pc-relative constants must match linker flags or relocation tests can report misleading results. Debug verbosity levels can change output, so normal test runs must keep expected verbosity stable.

## Test/Build Signals

Build signals are successful compilation of all ISA 3.1 tests that include the header with vector types and ppc64 register names enabled. Runtime signals include stable result-buffer output, correct CR/XER/FPSCR capture, optional debug dumps at the requested verbosity, and successful pc-relative tests when the linker places sections at the expected offsets.
