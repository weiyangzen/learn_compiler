# Research: sources/valgrind/none/tests/ppc64/test_isa_3_1_R1_RT.c

## Purpose
Tests ISA 3.1 prefixed integer, quadword, and VSX-pair instructions in their `R=1` PC-relative form. It concentrates on RT/RS-style outputs and stores, including `paddi`, prefixed scalar loads/stores (`plbz`, `plhz`, `plha`, `plwz`, `plwa`, `pld`, `pst*`), quadword loads/stores (`plq`, `pstq`), and VSX pair load (`plxvp`).

## Important APIs/Data Structures
- Each `test_*_R1` function is a narrow inline-assembly wrapper for one mnemonic and displacement variant. Many use explicit `, 1` operands to select PC-relative addressing.
- `testgroup_generic` is the authoritative list of tested instruction/form pairs, using forms such as `RT,D(RA),R`, `RTp,D(RA),R`, `RSp,D(RA),R`, and `XTp,D(RA),R`.
- `test_paddi_*_R1` post-processes `rt` by subtracting `TEXT_BSS_DELTA` and replacing in-range results with stable eyecatchers such as `0xffff0012`.
- `current_test`, `current_cr`, and `current_fpscr` bridge the file-local test table to the shared helper state.

## Control Flow
The CLI and harness flow match the ISA 3.1 generic files, but `testfunction_generic` additionally calls `init_pcrelative_write_target` before iterating. For each instruction, it identifies form components, marks relative mode via `identify_instruction_by_func_name`, initializes source/target registers, executes the wrapper, prints normal register/buffer output, then calls `print_pcrelative_write_target` to report PC-relative store effects.

## Dependencies
- Requires `HAS_ISA_3_1`; the fallback `main` prints `NO ISA 3.1 SUPPORT`.
- Depends on `isa_3_1_helpers.h` and the shared implementation in `test_isa_3_1_common.c` for PC-relative buffer setup, `TEXT_BSS_DELTA`, `pcrelative_buff_addr`, iterator setup, and register printing.
- Uses inline PPC64 assembly with prefixed ISA 3.1 mnemonics and fixed architectural registers for some pair operations.
- Uses POSIX signal APIs and `setjmp` for optional recovery from illegal instructions or bad memory references.

## Integration Points
- Regression outputs are stabilized by the common PC-relative write target and by eyecatcher replacement for `paddi`, avoiding raw address dependence in `.stdout.exp`.
- Shares command-line filtering (`-a`, `-b`, `-c`, `-n`, `-r`, `-s`) and debug controls (`-d`, `-f`, `-j`, `-m`, `-p`, `-z`) with the other ISA 3.1 harness executables.
- The form parser treats `_R1` names as relative-address tests, which suppresses normal RA printing and changes load/store buffer interpretation.

## Risks
- Raw PC-relative placement depends on linker/code layout; the file mitigates this with `TEXT_BSS_DELTA`, but layout drift is still a risk for expected-output stability.
- Some wrappers use fixed registers such as `20` and `24`, so compiler register allocation and ABI assumptions must remain compatible with the harness.
- The test table includes a duplicate `plwz off64_R1` entry, so changes to expected test counts must account for that duplicate.
- Unsupported hardware, assembler, or Valgrind decode support typically manifests as `SIGILL`, making `-j` useful for local triage.

## Test/Build Signals
- Successful runs end with `All done. Tested ... different instruction groups` after printing register and PC-relative buffer effects.
- Unsupported builds print `NO ISA 3.1 SUPPORT`.
- The basename's `.vgtest`, `.stdout.exp`, and `.stderr.exp` files are the practical build/test oracle; compile comments specify 64-bit GCC with `-mregnames -maltivec -m64`.
