# Research: sources/valgrind/none/tests/ppc32/twi.c

## Purpose

`twi.c` tests PPC immediate trap-word behavior for all 32 trap-option encodings against the immediate value `-100`. PPC64 builds also test immediate trap-doubleword behavior. The program reports whether representative operands cause a trap.

## Important APIs and Data Structures

- Signal recovery uses `env_sigtrap`, `handler_sigtrap()`, `setjmp()`, `longjmp()`, `sigaction()`, and `SIGTRAP`.
- `try(char *who, void (*maybe_traps)(long), long arg)` wraps one candidate trap instruction and prints the observed trap result.
- `twi_0_neg100` through `twi_31_neg100` are inline assembly wrappers for `twi TO, rA, -100`.
- Under `__powerpc64__`, `tdi_0_neg100` through `tdi_31_neg100` wrap `tdi TO, rA, -100`.
- `TWI_GROUP()` and optional `TDI_GROUP()` macros generate the test matrix.

## Control Flow

`main()` runs each `twi_*_neg100` wrapper with `-150`, `-100`, and `-50`. For each invocation, `try()` installs a temporary SIGTRAP handler, calls the wrapper, catches a trap via `longjmp()`, restores the default handler, and prints `TRAP` or `no trap`. PPC64 builds repeat the same pattern for `tdi`.

## Dependencies

The file depends on PPC assembler support for `twi` and optional `tdi`, POSIX signal handling, `setjmp`, `assert`, and standard I/O. The immediate operand is encoded directly in every assembly template.

## Integration Points

This source belongs to Valgrind's PPC `none` trap-instruction tests. It complements `tw.c` by validating immediate-form trap decoding, condition evaluation, and SIGTRAP delivery under Valgrind.

## Risks

The expected matrix relies on correct signed and unsigned interpretation of the trap-option bits. If Valgrind or the host maps the trap to a different signal or fails to resume correctly after `longjmp()`, output diverges. Compiler or assembler syntax changes around immediate trap forms would break the wrapper definitions.

## Test and Build Signals

PPC32 runs should print 96 `twi_*_neg100` result lines. PPC64 runs should additionally print 96 `tdi_*_neg100` result lines. A correct run exits 0 after restoring the signal handler for every probe.
