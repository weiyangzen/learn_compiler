# Research: sources/valgrind/none/tests/mips64/test_fcsr.c

## Purpose

`test_fcsr.c` validates MIPS FCSR exception/status behavior around `round.w.d`. It performs two double-to-word rounding operations, records FCSR after each, normalizes platform-preset bits, and prints both values.

The substantive path is compiled only with `__mips_hard_float`.

## Important APIs/Data Structures

- `RegWord out[] = {0, 0}` stores two captured FCSR values.
- `FCSR_NAN2008`, `FCSR_ABS2008`, `FLAGS_RM_MASK`, and `CLEAR_PRESETBITS_FCSR(fcsr)` clear hardware-preset NAN2008 and ABS2008 bits before printing.
- Inline assembly saves the original FCSR in `$a1`, uses `$t0` to load double bit patterns, transfers them to `$f0`, clears FCSR, executes `round.w.d`, records FCSR, and restores the original FCSR.
- `FMT_REGWORD` from `pub_core_basics.h` formats `RegWord` values in the output string.

## Control Flow

`main()` enters the inline assembly block on hard-float builds. The first test loads bit pattern `0x405ee0a3d70a3d71`, clears FCSR, rounds it to word, and stores the resulting FCSR at `out[0]`. The second test repeats with bit pattern `0x3ff0000000000000` and stores FCSR at `out[1]`. The saved original FCSR is restored before returning to C.

After assembly, the file prints both normalized values in one line.

## Dependencies

- Standard C dependency: `<stdio.h>`.
- Local dependency: `pub_core_basics.h` for `RegWord` and `FMT_REGWORD`.
- Requires MIPS hard-float, 64-bit load-immediate support (`dli`), `dmtc1`, FCSR access, and `round.w.d`.
- Uses fixed registers `$a1`, `$a2`, `$t0`, and `$f0`.

## Integration Points

- Integrates with `test_fcsr.vgtest` and `test_fcsr.stdout.exp`.
- Targets Valgrind's FCSR exception flag modeling for inexact/non-inexact double rounding cases.
- The preset-bit clearing macro makes the test stable across MIPS platforms with different NAN2008/ABS2008 defaults.

## Risks

- Unsupported hard-float builds return zero without exercising the test.
- The inline assembly depends on exact register sizes and double bit patterns; changing to a 32-bit ABI would require review.
- Output is a single line, so a formatting change breaks expected-output comparison.
- The clobber list names `$f0`; assembler/compiler support for that clobber spelling is target-specific.

## Test/Build Signals

- Active run signal: stdout begins `FCSR::1:` and includes two normalized hex FCSR values.
- Correctness signal: the two values match `test_fcsr.stdout.exp` under the Valgrind harness.
- Inactive build signal: no substantive stdout when `__mips_hard_float` is not defined.
