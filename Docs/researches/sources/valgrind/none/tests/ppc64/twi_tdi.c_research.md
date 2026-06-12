# Research: sources/valgrind/none/tests/ppc64/twi_tdi.c

## Purpose
This PowerPC test exercises the immediate trap instructions `twi` and, on 64-bit PowerPC builds, `tdi`. It verifies which trap-option encodings raise `SIGTRAP` for representative inputs around the immediate `-100`.

## Important APIs/data structures
The test uses `jmp_buf env_sigtrap`, `setjmp`, and `longjmp` to recover from traps. `try()` installs a `SIGTRAP` handler with `sigaction`, calls a candidate inline-assembly wrapper, restores the default handler, and prints whether a trap occurred.

## Control flow
`main()` expands `TWI_GROUP` for trap option values `0..31`, calling each generated `twi_<n>_neg100()` with `-150`, `-100`, and `-50`. Under `__powerpc64__`, it repeats the same matrix for `tdi_<n>_neg100()`.

## Dependencies
It depends on PowerPC assembler support for `twi` and optional `tdi`, POSIX signal APIs, and C library setjmp support. The source is architecture-specific and belongs under the `ppc64` test directory.

## Integration points
The printed matrix is consumed by Valgrind's none-tool regression harness and expected-output files. It probes instruction decoding, condition evaluation, signal delivery, and recovery from guest traps.

## Risks
Signal recovery depends on `SA_NODEFER` and on the trap mapping to `SIGTRAP`; host kernels or assemblers with different PowerPC behavior could alter output. The `tdi` section is intentionally gated because it is not valid for all PowerPC targets.

## Test/build signals
A successful run prints `TRAP` or `no trap` for every encoded comparison and exits `0`. Build failures indicate missing PowerPC instruction support; runtime divergence indicates a decoder, condition-code, or trap-delivery regression.
