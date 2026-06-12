# Research: sources/valgrind/none/tests/mips64/rounding_mode.h

## Purpose

`rounding_mode.h` provides small MIPS hard-float helpers used by FPU rounding tests. It names the four FCSR rounding modes, implements direct FCSR rounding-mode writes, and clears floating-point condition-code bits before individual test cases.

All definitions are guarded by `#if defined(__mips_hard_float)`.

## Important APIs/Data Structures

- `round_mode_t` enumerates `TO_NEAREST`, `TO_ZERO`, `TO_PLUS_INFINITY`, and `TO_MINUS_INFINITY` with values matching the low two FCSR rounding-mode bits.
- `round_mode_name[]` maps those enum values to printed names: `near`, `zero`, `+inf`, and `-inf`.
- `set_rounding_mode(round_mode_t mode)` reads FCSR register `$31`, clears the low two bits by shifting right then left, adds the selected mode value, and writes FCSR back.
- `clear_fcc()` reads FCSR, masks it with `0x17FFFFF`, and writes it back to clear floating-point condition-code state used by tests.

## Control Flow

`set_rounding_mode()` is a switch over the four enum values. Every branch uses the same pattern: `cfc1` to read FCSR, `srl`/`sll` to clear the mode bits, optional `addiu` to set the desired mode, and `ctc1` to restore FCSR.

`clear_fcc()` is a single inline-assembly block with no branches. It preserves only the masked FCSR bits and writes the result back.

## Dependencies

- Requires MIPS hard-float support and assembler acceptance of `cfc1`/`ctc1`.
- Uses temporary GPR `$t0` in inline assembly and declares it clobbered.
- Consumers depend on this header being included only once or otherwise avoiding multiple-definition issues, because it defines functions and a global name array in the header.

## Integration Points

- Used by `round.c` to iterate over FCSR rounding modes and reset condition-code state before conversion checks.
- Provides the string names that appear in stdout and therefore in expected-output comparisons.
- Directly targets Valgrind's modeling of MIPS FCSR state transitions.

## Risks

- The header lacks include guards. Re-including it in one translation unit would redefine the enum, array, and functions.
- `round_mode_name` is a writable global `char *` array rather than `static const`, so including it from multiple translation units would create link conflicts.
- The FCSR mask in `clear_fcc()` is a literal; if the test suite broadens to other FCSR layouts, the intended preserved/cleared bit set needs review.
- There is no `default` case in `set_rounding_mode()`, so invalid enum values leave FCSR unchanged.

## Test/Build Signals

- Compile signal: hard-float MIPS builds must accept the FCSR inline assembly.
- Runtime signal in consumers: printed rounding-mode headers should cycle through `near`, `zero`, `+inf`, and `-inf`.
- Correctness is observed indirectly through consumer tests that compare rounded conversion outputs and FCSR values.
