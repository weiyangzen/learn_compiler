# Research: sources/valgrind/none/tests/arm/neon128.c

## Purpose

`neon128.c` is a standalone ARM NEON regression test program for Valgrind's `none/tests/arm` suite. It emits deterministic textual traces for a broad set of 128-bit NEON `q` register instructions so Valgrind can compare translated/emulated instruction behavior against an expected stdout file. The program is not an application library; its job is to compile into the `neon128` test binary, execute many hand-written inline-assembly instruction cases, and print the resulting vector register words and, for saturating operations, the FPSCR state.

The file's opening comment documents direct manual compile modes for ARM and Thumb using Cortex-A8/NEON options. In the test suite, `neon128.vgtest` names `prog: neon128`, and the local `Makefile.am` references `neon128`, `neon128.stdout.exp`, and `neon128_CFLAGS`, so this source integrates with the Valgrind automake/regtest harness as a compiled executable with expected output.

## Important APIs and Data Structures

The only C function besides `main` is `static inline unsigned int f2u(float x)`, which type-puns a `float` through a local union to its IEEE-754 bit pattern. The floating-point sections use it to feed exact binary representations into `vdup.i32`/NEON operands, including `NAN`, `INFINITY`, signed zeros, small fractions, and large values.

`const unsigned int mem[]` is a fixed 16-word seed buffer. Several test macros load `q` registers from this buffer with `vldmia` so each instruction is exercised with non-uniform lane data in addition to simple duplicated scalar values. Output buffers are local `unsigned int out[4]` arrays, printed as four 32-bit words in high-to-low display order (`out[3]` through `out[0]`).

The file is structured around macro APIs that generate inline assembly test cases:

- `TESTINSN_imm(instruction, QD, imm)` initializes a destination vector, runs an immediate-form instruction, stores `QD`, prints it, then repeats with `QD` loaded from `mem`.
- `TESTINSN_un(instruction, QD, QM, QMtype, QMval)` prepares one source vector through `vdup.<type>` and also repeats with memory-loaded data.
- `TESTINSN_un_q(...)` is the unary saturating/flag-aware version. It clears FPSCR through an encoded `vmsr FPSCR, r4`, runs the instruction, stores output, reads FPSCR through `vmrs r4, FPSCR`, and prints the FPSCR word.
- `TESTINSN_bin(...)` prepares two source vectors with duplicated scalar values and prints the destination vector. A second memory-loaded variant exists but is compiled out inside a block comment.
- `TESTINSN_bin_f(...)` is a binary floating-point variant that initializes the destination to `0x3f800000` (`1.0f`) before running the instruction and also includes a memory-loaded `QM` pass.
- `TESTINSN_bin_q(...)` is the binary saturating/flag-aware version; it clears/reads FPSCR around the instruction and has both duplicated-source and memory-loaded-source cases.
- `TESTINSN_dual(...)` handles instructions that modify two vector registers, storing and printing both.

The `MOVE_to_FPSCR_from_R4` and `MOVE_to_R4_from_FPSCR` macros encode `vmsr`/`vmrs` with `.word` values that differ under `__thumb__` versus ARM mode. This avoids relying on assembler syntax acceptance while still testing both instruction set modes.

## Control Flow

`main` is a long linear sequence of test sections. Each section prints a banner such as `---- VADD ----`, then invokes one of the test macros many times with an instruction string, register operands, lane type, and seed values. There are no branches driven by runtime input; `argc` and `argv` are unused. The control-flow shape is intentionally simple so the expected output is stable.

The instruction coverage starts with immediate and register move/logical operations (`VMOV`, `VMVN`, `VORR`, `VBIC`, `VDUP`) and proceeds through integer arithmetic, boolean operations, extraction, pairwise/halving/rounding/saturating operations, comparisons, shifts, widening/narrowing operations, interleaving/deinterleaving, multiply/accumulate families, and scalar-lane multiply forms. Later sections exercise floating-point arithmetic and comparisons (`VADD`, `VSUB`, `VABD`, `VMUL`, `VMLA`, `VMLS`, `VCVT`, `VMAX`, `VMIN`, `VRECPE`, `VRECPS`, `VRSQRTS`, `VRSQRTE`, etc.).

Most macro expansions follow this internal flow: initialize `Qd` with a recognizable pattern or previous accumulator value, initialize `Qm`/`Qn` from duplicated scalar values or the `mem` fixture, execute the literal instruction string, store the target register(s) to C arrays with `vstmia`, and print a normalized line containing the instruction text, result words, input value tags, and possibly FPSCR. Saturating tests clear FPSCR before each instruction so the printed saturation flag reflects that instruction case rather than an earlier case.

## Dependencies

The file includes only `<stdio.h>` and `<math.h>`. `stdio.h` is used for all output; `math.h` supplies `NAN` and `INFINITY` constants used in floating-point tests.

The real dependencies are toolchain and target features: the source requires GCC-style extended inline assembly, ARM/Thumb code generation, NEON `q` registers, and VFP/NEON FPSCR access. The top-of-file compile examples use `gcc -O -g -Wall -mcpu=cortex-a8 -mfpu=neon -mfloat-abi=softfp` with either `-marm` or `-mthumb`. The test-suite build reference found by filename search indicates automake also supplies Cortex-A8/NEON-oriented `neon128_CFLAGS`.

The generated binary depends on an execution environment capable of running ARM NEON instructions. Under Valgrind, it depends on Valgrind's ARM instruction decoder and IR translation correctly modeling the tested NEON instructions, lane widths, saturation behavior, FPSCR QC flag behavior, and floating-point corner cases.

## Integration Points

`neon128.c` integrates with the Valgrind test suite through the `none/tests/arm` harness. The companion `.vgtest` file identifies the executable name as `neon128`, while `Makefile.am` lists the test binary and expected stdout artifact. The program's stdout format is therefore a test contract: banner strings, instruction strings, result word ordering, input annotations, and FPSCR formatting all need to remain stable unless the expected output is regenerated intentionally.

The inline assembly strings are also integration points with the assembler. Each macro passes register names like `q0` through `q15` as clobbers and embeds the instruction under test as a string literal. The `.word` encodings for FPSCR moves are mode-sensitive integration points with ARM versus Thumb instruction encodings.

For compiler-learning research, this file is a high-density corpus of real NEON instruction syntax and observable behavior cases. It is especially useful for studying how a test driver isolates instruction semantics through fixed vector seeds, deterministic output serialization, and explicit flag capture.

## Risks

The source is highly architecture-specific and will not compile on non-ARM hosts or ARM toolchains without NEON support. It also assumes GCC-compatible inline assembly and named NEON register clobbers; other compilers may reject the asm constraints or the literal instruction strings.

Because the test uses extensive macros, small changes to a macro can alter hundreds of output lines. Output ordering and formatting are part of the regression-test contract, so even cosmetic printf changes can break expected stdout comparisons.

FPSCR handling uses hard-coded `.word` instruction encodings and clobbers `r4`. Incorrect encodings, missing `r4` clobbers, or assembler/ABI differences can corrupt state or make saturation-flag results misleading. The Thumb and ARM encodings must stay paired with the correct `__thumb__` mode.

Several tests depend on exact floating-point bit patterns, NaN/Infinity behavior, lane interpretation, and printed integer representations. Compiler flags, math constant definitions, or aggressive optimization changes could affect how constants are materialized before duplication. The direct union conversion in `f2u` keeps the intended bit-pattern handoff explicit, but strict portability remains limited by the target and compiler.

The source intentionally exercises edge values such as `(1 << 31) + ...`, negative shift counts encoded through duplicated integer values, saturating boundaries, aliasing register combinations, and memory-loaded vector patterns. These are good regression cases, but they also mean edits that appear to simplify operands may remove important decoder or execution coverage.

## Test and Build Signals

The file itself documents manual builds for both ARM and Thumb:

```sh
gcc -O -g -Wall -mcpu=cortex-a8 -mfpu=neon -mfloat-abi=softfp -marm -o neon128-a neon128.c
gcc -O -g -Wall -mcpu=cortex-a8 -mfpu=neon -mfloat-abi=softfp -mthumb -o neon128-t neon128.c
```

Local filename references show this source is expected to build as `neon128` in `sources/valgrind/none/tests/arm/Makefile.am`, with `sources/valgrind/none/tests/arm/neon128.vgtest` selecting that program for the Valgrind harness and `neon128.stdout.exp` serving as the output oracle.

I did not run a compile or the Valgrind test because the current workspace appears to be an x86/Linux research environment and the source requires an ARM NEON-capable compiler/runtime or cross-test setup. Static inspection confirms the file is self-contained C plus inline ARM NEON assembly and returns `0` after all print-based test cases.
