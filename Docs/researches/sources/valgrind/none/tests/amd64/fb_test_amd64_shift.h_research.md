# Research: sources/valgrind/none/tests/amd64/fb_test_amd64_shift.h

## Purpose

This header is a macro template for shift and rotate instruction testing in the `fb_test_amd64` harness. It generates helpers for plain shifts/rotates and double-precision shifts, varying operand width, count, input flags, and optional carry-dependent behavior.

## Important APIs/Data Structures

- Name-generation macros: `exec_op`, `exec_opq`, `exec_opl`, `exec_opw`, and `exec_opb`.
- `EXECSHIFT` emits the actual inline assembly, with different definitions for normal shifts, no-byte instructions, and double-precision shift forms.
- Generated functions execute qword, long, word, and optionally byte forms.
- Macro controls:
  - `OP` supplies the shift or rotate mnemonic.
  - `OP_SHIFTD` enables three-operand double-shift behavior.
  - `OP_NOBYTE` disables byte helpers.
  - `OP_CC` repeats selected carry-dependent checks.
- Depends on `CC_*`, `CC_MASK`, `int64`, `xxprintf`, `stringify`, and `glue`.

## Control Flow

Each generated width helper sets incoming flags, executes the configured shift using `%cl` or an explicit operand as the count, captures flags, masks overflow when the count is not one, and records the result through `xxprintf`. Generated `exec_op()` iterates over all combinations of six input condition-code bits and invokes width helpers for counts in supported ranges. Generated `test_<OP>()` runs counts from 0 through 63 against two fixed high-entropy operand pairs.

## Dependencies

- Not standalone; it is included from `fb_test_amd64.c`.
- Requires amd64 GNU inline assembly and correct register constraints for `%cl` count operands.
- Depends on caller-provided macro state and condition-code constants.

## Integration Points

- Included by `fb_test_amd64.c` for `shl`, `shr`, `sar`, `rol`, `ror`, `rcr`, and `rcl`.
- Generated output participates in the parent harness MD5 digest.
- Its explicit overflow-bit masking encodes the x86 rule that overflow is undefined for shift counts other than one.

## Risks

- Count masking rules vary by operand width; helper conditions for long and word forms must remain aligned with amd64 semantics.
- Carry-dependent rotates need incoming-flag coverage, making `OP_CC` important for correctness.
- Undefined overflow handling is normalized in the header; changing that logic can create false MD5 differences.
- Macro leakage or missing undefines can affect later template instantiations.

## Test/Build Signals

- Build signal: the parent harness compiles after each shift/rotate template expansion.
- Runtime signal: generated records cover every count from 0 to 63 for two operand patterns and are hashed by `xxprintf`.
- Failure signal: changed parent MD5, invalid inline assembly, or crashes indicate shift/rotate semantic or template expansion problems.
