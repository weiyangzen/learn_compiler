# Research: sources/valgrind/none/tests/ppc32/mftocrf.c

## Purpose

`mftocrf.c` tests the optional assembler-supported `mtocrf` and `mfocrf` instructions. These instructions move selected condition-register fields to or from a general-purpose register.

## Important APIs and Data Structures

- `try_mtocrf(int x)` initializes CR to `0x31415927`, executes `mtocrf 4,x`, then returns the resulting CR via `mfcr`.
- `try_mfocrf(int x)` initializes CR from `x`, clears the result register, executes `mfocrf result,64`, and returns the result.
- `HAVE_AS_PPC_MFTOCRF` gates actual assembly usage. Without it, both helpers return `42`.

## Control Flow

`main` first iterates over all 32 single-bit integer inputs and prints `try_mtocrf(1 << i)`. It then starts from `j = 1`, multiplies by 3 each iteration, and prints `try_mfocrf(j)` for 32 values. A blank line separates the two instruction families.

## Dependencies

- `<stdio.h>` and `config.h`.
- Configure-time detection of assembler support through `HAVE_AS_PPC_MFTOCRF`.
- PPC assembler support for `mtcr`, `mtocrf`, `mfcr`, `li`, and `mfocrf` when enabled.

## Integration Points

This test integrates with the PPC Valgrind suite as a conditional instruction test. The fallback path allows the file to compile on assemblers that do not recognize the instructions, while expected output for a real test run depends on whether support is configured.

## Risks

- The source comments note that bits outside the requested `mfocrf` field are undefined. Some processors may return the whole CR, but that is not guaranteed.
- When `HAVE_AS_PPC_MFTOCRF` is absent, the program still runs but only prints the sentinel value `42`, which is a build-configuration signal rather than an instruction semantic test.
- Inline assembly clobbers only `cc`; changes to surrounding code should preserve the explicit CR setup/readback sequence.

## Test and Build Signals

With assembler support, output consists of 32 `mtocrf` result lines, a blank line, then 32 `mfocrf` result lines. Without support, all helper calls return `0x0000002a` in the current printf format, signaling that the instruction path was compiled out.
