# Research: sources/valgrind/none/tests/nanomips/branches.c

## Purpose

`branches.c` is a nanoMIPS control-flow regression test. It uses inline assembly macros to exercise compact unconditional branches, branch-and-link forms, register jumps, bit-test branches, compare branches, immediate compare branches, zero/sign branches, and a compact branch-to-register sequence.

## Important APIs/Data Structures

- `TESTINST1` and `TESTINST2` test `bc` with different skipped instruction layouts.
- `TESTINST3` combines `balc`, `bc`, and `jrc` to validate link-register return control flow.
- `TESTINST3j` tests `jalrc` and `jrc` through computed labels.
- `TESTINST3b` tests `balrsc` and return-address behavior.
- `TESTINST4` tests three-register compare branches such as `beqc`, `bgec`, `bgeuc`, `bltc`, `bltuc`, and `bnec`.
- `TESTINST5` tests one-register zero/sign branches such as `beqzc`, `bnezc`, `bgezc`, `bgtzc`, `blezc`, and `bltzc`.
- `TESTINST5i` tests immediate and bit-test branches such as `bbeqzc`, `bbnezc`, `beqic`, `bgeic`, `bgeiuc`, `bltic`, `bltiuc`, and `bneic`.
- `TESTINST6` tests `brsc` in a loop-shaped control-flow sequence.

## Control Flow

`main()` prints a header for each instruction family and expands many macro calls with varied initial register values, comparison values, immediates, and destination/source register aliases.

Each macro emits `.set push`, `.set noreorder`, moves C values into requested nanoMIPS registers, executes a branch pattern, conditionally skips one or more `addiu` instructions, copies the resulting register value back to C, restores assembler settings, and prints the instruction name plus observed result and inputs. Branch labels include the test values in their names to keep inline-assembly labels unique.

## Dependencies

- Standard C dependency: `<stdio.h>`.
- Requires a compiler/assembler accepting nanoMIPS inline assembly mnemonics including `bc`, `balc`, `jrc`, `jalrc`, `balrsc`, `brsc`, compact compare branches, and bit-test branches.
- Uses MIPS/nanoMIPS register aliases in clobber lists, including `$a*`, `$t*`, and `$s*`.
- Depends on `.set noreorder` to preserve the intended instruction layout.

## Integration Points

- Built as the `branches` check program by the nanoMIPS `Makefile.am`.
- Paired with `branches.vgtest` and `branches.stdout.exp`.
- Exercises Valgrind's nanoMIPS branch decoding, condition evaluation, link register updates, computed jump targets, compact branch offsets, and no-delay-slot control-flow behavior.

## Risks

- Inline label generation concatenates operand values into labels; adding values with characters invalid in labels would break assembly.
- The macros rely on exact fall-through arithmetic to encode taken/not-taken outcomes; changing any `addiu` constant changes expected output.
- Some clobber lists use register names generated from macro parameters, so compiler support for those aliases is required.
- Control-flow tests are sensitive to assembler reordering, making `.set noreorder` essential.

## Test/Build Signals

- Build signal: successful C compilation with nanoMIPS inline assembly.
- Runtime signal: stdout includes headers such as `---bc---`, `---balrsc---`, `---bbeqzc---`, compare-branch sections, `---brsc---`, and zero/sign branch sections.
- Correctness signal: `branches.vgtest` stdout diff against `branches.stdout.exp`.
