# Research: sources/valgrind/none/tests/ppc32/tw.c

## Purpose

`tw.c` tests PPC trap-word instruction behavior for all 32 trap-option encodings, and on PPC64 also tests trap-doubleword encodings. It records whether each instruction traps for representative operands below, equal to, and above the comparison value.

## Important APIs and Data Structures

- Signal recovery uses `static jmp_buf env_sigtrap`, `handler_sigtrap()`, `setjmp()`, `longjmp()`, and `sigaction(SIGTRAP, ...)`.
- `try(char *who, void (*maybe_traps)(long,long), long arg1, long arg2)` installs the handler, calls one candidate instruction wrapper, restores the default handler, and prints `TRAP` or `no trap`.
- `tw_0` through `tw_31` are inline assembly wrappers for `tw TO, rA, rB`.
- Under `__powerpc64__`, `td_0` through `td_31` similarly wrap `td TO, rA, rB`.
- `TW_GROUP()` and optional `TD_GROUP()` macros drive the three representative input pairs for each trap option.

## Control Flow

`main()` expands `TW_GROUP(0)` through `TW_GROUP(31)`. Each expansion calls `try()` three times with `(-150, -100)`, `(-100, -100)`, and `(-50, -100)`. `try()` installs a SIGTRAP handler, invokes the assembly wrapper, detects trap delivery through `setjmp()`/`longjmp()`, restores `SIG_DFL`, and prints the result. PPC64 builds repeat the same sequence for doubleword `td` instructions.

## Dependencies

The file depends on PPC assembler support for `tw` and optional `td`, POSIX signal APIs, `setjmp`, `assert`, and standard I/O. It assumes traps are delivered as `SIGTRAP` in the test environment.

## Integration Points

This is a Valgrind PPC `none` test that validates trap instruction translation and signal behavior. Its output is a complete matrix of trap-option encoding versus operand relation, suitable for expected-output comparison.

## Risks

Signal handling must be restored after each probe or later tests could be affected. `longjmp()` from a signal handler is intentionally simple here but would be unsafe for complex state. Host or Valgrind differences in trap delivery, signed/unsigned comparison interpretation, or PPC64 availability can change output. The repeated wrapper pattern makes accidental omission or mismatch of a trap option easy to miss without checking the full matrix.

## Test and Build Signals

Successful PPC32 runs should print 96 `tw_*` result lines. PPC64 runs should additionally print 96 `td_*` result lines. Failures of `sigaction()` abort through `assert`, and Valgrind translation failures would usually appear as illegal instruction, missing signal, or wrong `TRAP`/`no trap` output.
