# Research: sources/valgrind/exp-bbv/tests/ppc32-linux/ll.S

## Purpose
PPC32 Linux assembly version of the deterministic `linux_logo` workload for exp-bbv regression testing.

## Important APIs/Data Structures
Exports `_start`, includes `logo.include`, defines uname/sysinfo offsets, syscall constants, and pseudo base registers `BSS_BEGIN` and `DATA_BEGIN`. The LZSS decompressor uses PPC registers for flag bytes, match offsets, lengths, output buffers, and ring-buffer state.

## Control Flow
Startup initializes BSS and data base registers, decompresses the logo by alternating literal bytes and offset/length copies, writes the logo, then builds formatted version and system-summary lines with helper routines such as `strcat`, `find_string`, and `center_and_print`. Commented-out system calls show the original nondeterministic inputs that were removed.

## Dependencies
Depends on GNU PPC assembler syntax, 32-bit Linux/PPC syscall ABI, freestanding linkage, and symbols/helpers from `logo.include`.

## Integration Points
Built by the PPC32 exp-bbv makefile as `ll`. Its stdout, stderr, and postprocessed BBV output are compared against architecture-specific expectations.

## Risks
The hand-written decompressor depends on exact PPC instruction selection and flag behavior. Any tweak can change exp-bbv vectors. The static replacement for `/proc` and uname data must stay aligned with included data layout.

## Test/Build Signals
Successful signals are clean freestanding assembly/link, deterministic logo output, and expected exp-bbv post output after `filter_stderr`.
