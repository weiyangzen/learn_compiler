# Research: sources/valgrind/none/tests/ppc64/test_lxvx_stxvx.c

## Purpose
Tests `lxvx` and `stxvx` behavior across the ISA 2.07 to ISA 3.0 transition. The source comment explains that these mnemonics were big-endian extended forms of `lxvd2x`/`stxvd2x` before ISA 3.0, but became endian-aware unique instructions in ISA 3.0, so the test verifies Valgrind's handling of the compiled ISA level.

## Important APIs/Data Structures
- `buffer[BUFFER_SIZE]` is the memory target/source for load-store checks, initialized with asymmetric patterns by `initialize_buffer`.
- `vsxargs` and `build_vsx_table` provide aligned 128-bit VSX input pairs.
- Register globals bind callee-save GPR/FPR state and `vec_xt` for vector results.
- `test_lxvx` and `test_stxvx` are the core inline-assembly wrappers.
- `testgroup_vector_loadstore` and `test_group_table_t` describe the executable test set and dispatch function.

## Control Flow
`main` initializes selection flags and calls `do_tests`. `do_tests` builds VSX inputs, walks the group table, and invokes `testfunction_vector_loadstore` for each `lxvx`/`stxvx` entry. The test function iterates selected VSX argument pairs and buffer patterns, initializes memory/register state, prints the instruction and input buffer, executes the load/store wrapper, and prints the resulting vector or changed buffer.

## Dependencies
- Compiled under `HAS_ISA_2_07`; the instruction interpretation depends on whether the compiler targets ISA 2.07-era aliases or ISA 3.0 unique instructions.
- Uses `<altivec.h>` vector types, `memalign`, PPC64 inline assembly, and register variables.
- Uses standard headers for `getopt`, character handling, allocation, and printing.
- Expected-output variants such as `stdout.exp-p8` indicate platform/ISA-specific result baselines.

## Integration Points
- Integrated with Valgrind's PPC64 `none` tests through the same basename's `.vgtest`, `.stdout.exp-*`, and `.stderr.exp`.
- Provides a focused endian/load-store regression separate from the larger ISA 3.1 harness.
- The asymmetric buffer patterns are an integration guard against false positives where identical 32-bit chunks would hide wrong endian lane selection.

## Risks
- The same source mnemonic can assemble differently by target ISA, so build flags directly affect expected output.
- The small buffer and hand-written offsets require correct alignment and address selection to avoid testing the wrong bytes.
- `MAX_FLOAT_VSX_ARRAY_SIZE` references `MAX_MANTISSAS`, which is not locally defined in the visible snippet and may rely on unused code paths or external build context.
- Register-variable assumptions are PPC64 ABI-specific.

## Test/Build Signals
- Successful runs print `lxvx`/`stxvx` cases with buffer/vector data and compare against architecture-specific expected stdout.
- Unsupported or wrong ISA compilation changes the output pattern rather than necessarily failing compilation.
- The sibling `.vgtest` selects the executable and expected-output variant used by the Valgrind test runner.
