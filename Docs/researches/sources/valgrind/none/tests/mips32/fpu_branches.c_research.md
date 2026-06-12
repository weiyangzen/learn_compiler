# Research: sources/valgrind/none/tests/mips32/fpu_branches.c

## Purpose

This source is a Valgrind `none/tests` regression program for pre-MIPS32r6 floating-point condition-code branches and floating-point compare instructions. It exercises MIPS hard-float inline assembly for single-precision and double-precision paths, prints deterministic results, and relies on the surrounding Valgrind test harness to compare that output with `fpu_branches.stdout.exp`.

The entire substantive test is guarded by `#if defined(__mips_hard_float) && (__mips_isa_rev<6)`. On other builds, including soft-float or MIPS revision 6 and later, `main()` returns 0 without executing the branch/comparison cases.

## Important APIs and Data Structures

- `MAX_ARR` is fixed at 24 and drives every test loop.
- `fs_f` and `ft_f` are 24-element `float` operand tables.
- `fs_d` and `ft_d` are matching 24-element `double` operand tables, with some deliberately different `ft` magnitudes from the float table to produce distinct double expected output.
- `TESTINST1s(instruction, RDval)` and `TESTINST1d(instruction, RDval)` generate tests for normal `bc1f`/`bc1t` style branches where the branch has a delay-slot `nop` and the following `add.s`/`add.d` is executed only if control falls through.
- `TESTINST2s(instruction, RDval)` and `TESTINST2d(instruction, RDval)` generate tests for likely branches `bc1fl`/`bc1tl`, placing the floating-point add in the branch delay slot so annulled-delay-slot behavior affects the result.
- `TESTINST_CONDs(instruction, RDval)` and `TESTINST_CONDd(instruction, RDval)` generate tests for floating-point compare predicates by executing the predicate, branching with `bc1f`, and adding operands only when the predicate leaves the condition true.
- The observable interface is stdout via `printf`; each test line reports the instruction family, output value, and input operands.

The macro parameter `RDval` is not used as a runtime value. It is stringified into generated local labels such as `endbc1fs0`, preventing duplicate labels when the same macro is expanded repeatedly.

## Control Flow

For supported targets, `main()` runs a sequence of labeled test groups. Each group iterates `i` from 0 through `MAX_ARR - 1`, expanding one single-precision and one double-precision macro per operand pair.

The first four groups validate FPU branch instructions against `c.eq.s`/`c.eq.d`:

- `BC1F`: branch when `fs != ft`; output remains `fs` on branch and becomes `fs + ft` on fall-through.
- `BC1T`: branch when `fs == ft`; output remains `fs` on branch and becomes `fs + ft` on fall-through.
- `BC1FL`: branch-likely false; the delay-slot add runs only when the false branch is taken.
- `BC1TL`: branch-likely true; the delay-slot add runs only when the true branch is taken.

The remaining groups validate compare predicates by running the compare instruction and then `bc1f` over the add. The tested single/double predicate pairs are:

- `c.f.s` / `c.f.d`
- `c.un.s` / `c.un.d`
- `c.eq.s` / `c.eq.d`
- `c.ueq.s` / `c.ueq.d`
- `c.olt.s` / `c.olt.d`
- `c.ult.s` / `c.ult.d`
- `c.ole.s` / `c.ole.d`
- `c.ule.s` / `c.ule.d`
- `c.sf.s` / `c.sf.d`
- `c.ngle.s` / `c.ngle.d`
- `c.seq.s` / `c.seq.d`
- `c.ngl.s` / `c.ngl.d`
- `c.lt.s` / `c.lt.d`
- `c.nge.s` / `c.nge.d`
- `c.le.s` / `c.le.d`
- `c.ngt.s` / `c.ngt.d`

Every inline assembly block starts with `.set noreorder` so the assembler preserves branch delay-slot layout, moves C operands into `$f0` and `$f2`, executes the compare/branch sequence, moves the final `$f0` result back to a C variable, then restores `.set reorder`.

For unsupported targets, the alternative `main()` has no test flow beyond returning 0.

## Dependencies

- Requires a MIPS C compiler that supports GCC-style inline assembly, hard-float constraints, and the tested MIPS FPU instructions.
- Depends on `<stdio.h>` only for output.
- Uses MIPS FPU registers directly. Single-precision clobbers include `$f0` and `$f2`; double-precision paths also list paired registers such as `$f1` and `$f3`.
- Assumes pre-r6 MIPS branch-likely instructions are accepted by the assembler. This is why the source excludes `__mips_isa_rev >= 6`.
- The Valgrind test harness integration is external to the C file but local to the same test directory: `fpu_branches.vgtest` names `prog: fpu_branches`, gates execution with `../../../tests/mips_features fpu && !(../../../tests/mips_features mipsr6)`, and runs with `vgopts: -q`.

## Integration Points

- `sources/valgrind/none/tests/mips32/Makefile.am` lists `fpu_branches` in `check_PROGRAMS`, so the program is built with the other MIPS32 `none` tests.
- The same `Makefile.am` includes `fpu_branches.stdout.exp` and `fpu_branches.vgtest` in `EXTRA_DIST`, making the expected output and test descriptor part of the distributed test data.
- `fpu_branches.stdout.exp` is the golden stdout file. It is large enough to cover all printed groups and operand iterations, with `wc -l` reporting 980 lines.
- The source intentionally tests Valgrind's MIPS instruction decoding/execution for FPU branches, branch-likely delay-slot behavior, FPU condition flags, and single/double arithmetic results as seen through guest execution.

## Risks

- The test is highly sensitive to assembler scheduling. Removing `.set noreorder`, moving the `nop`, or changing where the add sits relative to a likely branch would change the tested architectural behavior.
- Inline assembly register constraints and clobber lists are architecture-specific. Incorrect clobbers can let the compiler allocate overlapping FPU registers or make wrong assumptions around `$f0`/`$f2`.
- The double compare macro clobber list for `TESTINST_CONDd` repeats `$f2` and does not list `$f3`, unlike the other double macros. That may be harmless for current compilers or an oversight; it is a maintenance risk if compiler allocation changes.
- Comments in some group headers use informal predicate descriptions. For example, "ordered(fs, ft) or (fs < ft)" is not the precise IEEE-style definition of ordered less-than; the actual instruction mnemonic is the authoritative behavior.
- The operand tables contain no NaNs, so unordered/signaling predicate coverage verifies the normal-number output path but not exception behavior or true unordered cases.
- Because unsupported platforms compile a trivial `main()`, accidental execution outside the intended MIPS hard-float/pre-r6 environment can appear as a successful empty test unless the harness prerequisite is respected.

## Test and Build Signals

- Build signal: `fpu_branches` is included in `check_PROGRAMS` in `sources/valgrind/none/tests/mips32/Makefile.am`; common MIPS32 test flags include `@FLAG_M32@`.
- Harness signal: `sources/valgrind/none/tests/mips32/fpu_branches.vgtest` selects the binary, requires FPU support, excludes MIPS r6, and runs Valgrind quietly with `-q`.
- Expected-output signal: `sources/valgrind/none/tests/mips32/fpu_branches.stdout.exp` is the comparison oracle for stdout and contains 980 lines.
- Source-level signal: on unsupported compiler/ISA configurations, the program still builds but returns 0 without printing the expected test transcript, so meaningful validation depends on the `.vgtest` prerequisite gate.
