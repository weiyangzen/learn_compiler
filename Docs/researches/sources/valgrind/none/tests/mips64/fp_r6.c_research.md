# Research: sources/valgrind/none/tests/mips64/fp_r6.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6c592c7e7b57_0001: lines 1-4851
- chunk_f29963a0e903_0002: lines 4852-7300

## Synthesized Findings

### chunk_6c592c7e7b57_0001 lines 1-4851

# Chunk Research: chunk_6c592c7e7b57_0001

Source path: `sources/valgrind/none/tests/mips64/fp_r6.c`  
Line range: 1-4851

## Purpose And Scope

This chunk contains the test harness definitions and the first large section of `main` for a Valgrind MIPS64 Release 6 floating-point instruction test. The file is a standalone C program that emits textual result traces for MIPS FPU operations, using GCC-style inline assembly to force exact MIPS instructions and register choices. The code is compiled for MIPS targets and only executes the test body when `__mips_isa_rev >= 6`.

The covered body tests MIPS R6 scalar single/double floating-point operations, selection/classification instructions, and the beginning of an exhaustive floating-point comparison matrix. The chunk ends in the middle of the single-precision signaling unordered-less-than comparison matrix.

## APIs And Harness Macros

- Public C entry point: `int main(void)` begins at line 318.
- Header dependency: `<stdio.h>` for all trace output.
- Local type punning helpers:
  - `u_double` stores a `double` and an oversized `long long bits[11]` member.
  - `u_float` stores a `float` and an oversized `unsigned bits[11]` member.
  - These unions are declared but are not used in this chunk.
- Global operand tables:
  - `mem[]`: 31 `double` arithmetic operands.
  - `mem1[]`: 31 `float` arithmetic operands.
  - `mem2[]`: 12 `unsigned int` words, unused in this chunk.
  - `condition[]`: 11 `unsigned long long` values used as double-width select predicates or injected FPR bit patterns.
  - `condition1[]`: 11 `unsigned` values used as single-width select predicates or injected FPR bit patterns.
  - `flt[]`: 12 raw single-precision bit patterns covering infinities, signed zeros, finite positives/negatives, subnormal-like payloads, and NaN-ish values.
  - `dbl[]`: 12 raw double-precision bit patterns covering analogous double cases.

The macro API is the main internal abstraction:

- `TEST1_S` / `TEST1_D`: binary single/double tests for `max`, `maxa`, `min`, and `mina`. They load `FSval` and `FTval`, set FCSR `$31` to `0xC0000`, execute the instruction, read FCSR back, store `FD`, and print inputs, output, and FCSR.
- `TEST2_S` / `TEST2_D`: ternary fused multiply-add/subtract tests for `maddf` and `msubf`. They load `FS`, `FT`, and initial `FD`, set FCSR to `0xC0000 | rm`, execute, then print the initial accumulator, operands, result, and FCSR.
- `TEST3_S` / `TEST3_D`: selection tests where `FD` starts from a raw condition value, `FS` and `FT` are numeric operands, and the selected numeric result is printed.
- `TEST3_Sv2` / `TEST3_Dv2`: selection-zero tests where `FT` is the raw condition operand and `FD` starts as a numeric value; used for `seleqz` and `selnez`.
- `TEST4_S` / `TEST4_D`: unary rounding tests for `rint`, with FCSR set to `0xC0000 | rm`.
- `TEST5_S` / `TEST5_D`: unary classification tests for `class`, printing raw input and raw result bits.
- `TEST_CMP_S` / `TEST_CMP_D`: comparison predicate tests. They load raw bit-pattern operands, set FCSR to `0xC0000`, execute `cmp.*`, read FCSR, store the FPR result bit mask, and print raw operands, raw output, and FCSR.

All macros use inline assembly register operands such as `f0`, `f1`, etc. through preprocessor stringification. The clobber lists name the selected floating-point registers and `"memory"`.

## Control Flow

The chunk has one top-level runtime path:

1. `main` enters.
2. `#if (__mips_isa_rev >= 6)` controls whether the test code is compiled. In a non-R6 build, this chunk contributes no visible test logic except the rest of `main` outside this chunk.
3. `int rm` is declared to hold the FCSR rounding mode bits.
4. The program executes a long, sequential list of trace sections. There are no data-dependent branches in the covered test body.

Covered instruction groups:

- Lines 321-576: `TEST1_*` blocks for `max.s`, `maxa.s`, `min.s`, `mina.s`, then `max.d`, `maxa.d`, `min.d`, `mina.d`. Each group walks adjacent entries in `mem1[]` or `mem[]` and rotates FPR destination/source registers from `f0` through `f31`.
- Lines 577-772: `for (rm = 0; rm < 4; rm++)` repeats rounding-sensitive tests under all four FCSR rounding modes:
  - `maddf.s`, `msubf.s`, `maddf.d`, `msubf.d`
  - `rint.s`, `rint.d`
- Lines 774-846: select-family tests:
  - `sel.s`, `sel.d`
  - `seleqz.s`, `seleqz.d`
  - `selnez.s`, `selnez.d`
  These use the condition arrays to vary zero/nonzero and special bit patterns.
- Lines 848-870: `class.s` and `class.d`, using `flt[]` and `dbl[]`.
- Lines 872-4851: comparison matrix begins. It exhaustively pairs the 12 raw values in `flt[]` or `dbl[]` against each other for many predicates, using `TEST_CMP_S` and `TEST_CMP_D`.

Comparison sections fully covered in this chunk:

- Single precision quiet predicates: `cmp.af.s`, `cmp.un.s`, `cmp.eq.s`, `cmp.ueq.s`, `cmp.lt.s`, `cmp.ult.s`, `cmp.le.s`, `cmp.ule.s`, `cmp.or.s`, `cmp.une.s`, `cmp.ne.s`.
- Double precision quiet predicates: `cmp.af.d`, `cmp.un.d`, `cmp.eq.d`, `cmp.ueq.d`, `cmp.lt.d`, `cmp.ult.d`, `cmp.le.d`, `cmp.ule.d`, `cmp.or.d`, `cmp.une.d`, `cmp.ne.d`.
- Single precision signaling predicates started or covered: `cmp.saf.s`, `cmp.sun.s`, `cmp.seq.s`, `cmp.sueq.s`, `cmp.slt.s`, and the start of `cmp.sult.s`.

The chunk ends at line 4851 while `cmp.sult.s` cases are still being emitted.

## State And Data Flow

- There is no heap allocation and no persistent mutable global state.
- Runtime state is mostly FPU/FCSR state:
  - Macros write FCSR `$31` with `ctc1`.
  - Macros read FCSR back with `cfc1` into the same C `int fpcsr` variable used for initialization.
  - `rm` controls the low rounding-mode bits during `TEST2_*` and `TEST4_*`.
- Operand data is read from static global arrays. The tests intentionally pass either typed floating values (`mem`, `mem1`) or raw bit patterns (`condition`, `condition1`, `flt`, `dbl`) to exercise value and exception behavior.
- Inline assembly loads into exact FPRs, executes one requested instruction string, then stores the destination register back to a C local `out`.
- Output state is entirely textual through `printf`; the surrounding Valgrind test harness likely compares stdout against an expected output file.

## Dependencies And Integration Points

- Requires a MIPS compiler that supports:
  - `__mips_isa_rev`
  - MIPS FPU register names in inline assembly clobbers
  - MIPS R6 floating-point instructions such as `max.s`, `maddf.d`, `rint.s`, `class.d`, and `cmp.*`
- Depends on MIPS64 floating-point register and FCSR semantics. It is not portable C and will not build on non-MIPS compilers without target emulation/cross compilation.
- Runtime behavior is intended to exercise Valgrind's MIPS64 instruction decoder, floating-point emulation, FCSR handling, and output normalization for the `none/tests/mips64` test suite.
- The code uses exact FPR names and manual register rotation, so assembler syntax and ABI/FPU mode must match the test environment.

## Risks And Edge Cases

- The inline assembly constraints use memory operands and explicit FPR clobbers. Any compiler behavior change around FPR clobber naming, memory reloads, or FCSR access could alter generated code.
- The unions `u_double` and `u_float` contain arrays much larger than needed and are unused in this chunk, suggesting generated or copied scaffolding. They do not affect current behavior but may confuse maintenance.
- `mem2[]` is unused in this chunk; it may be used later or may be leftover data.
- Several macro invocations, especially `TEST5_*` and `TEST_CMP_*`, omit trailing semicolons because the macro body itself is a block. This is valid but fragile for mechanical edits.
- Raw floating-point bit patterns intentionally include infinities, signed zeros, NaN-like values, and subnormal-looking payloads. Host/compiler constant folding is avoided for comparison/class tests by loading raw integer arrays through assembly, but typed `mem`/`mem1` constants still depend on target floating representation.
- The comparison matrix is very repetitive and hand/generated expansion makes off-by-one or truncation errors hard to review manually.
- Since FCSR is explicitly overwritten inside most macros, any previous floating exception state is intentionally discarded. This is appropriate for isolated cases but important when interpreting output.

## Unresolved Cross-Chunk References

- `main` is not closed in this chunk. The enclosing `#if (__mips_isa_rev >= 6)`, any non-R6 fallback behavior, return statement, and final braces appear after line 4851.
- The `cmp.sult.s` section starts at line 4815 and continues past the chunk boundary. This report only covers cases through line 4851.
- Additional signaling single-precision predicates and likely double-precision signaling predicates continue in later chunks.
- `mem2[]` and the declared unions are not used in lines 1-4851; later chunks should confirm whether they are used or are dead scaffolding.


### chunk_f29963a0e903_0002 lines 4852-7300

# Chunk Research: chunk_f29963a0e903_0002

Source: `sources/valgrind/none/tests/mips64/fp_r6.c`, lines 4852-7300.

## Scope

This chunk is the final part of `main()`'s MIPS Release 6 floating-point compare test matrix. It is inside the `#if (__mips_isa_rev >= 6)` block opened earlier in the file and ends by closing that block, returning `0`, and closing `main`.

The chunk begins in the middle of the `cmp.sult.s` single-precision section, so the first visible lines are a continuation of a test group whose `printf("cmp.sult.s\n")` header and earlier operand rows are outside this chunk. From there it contains complete 12-by-12 operand matrices for more single-precision comparisons, then complete double-precision comparison matrices, and finally the function epilogue.

## APIs and Macros Used

The visible executable units are macro invocations, not ordinary function calls:

- `TEST_CMP_S(instruction, FD, FS, FT, FSval, FTval)` is used for single-precision compare instructions.
- `TEST_CMP_D(instruction, FD, FS, FT, FSval, FTval)` is used for double-precision compare instructions.
- `printf()` is used to print section labels before each instruction family.

The compare macros are defined before this chunk. Each macro expands to inline MIPS assembly that:

- declares an integer `fpcsr` initialized to `0xC0000`;
- loads `FSval` and `FTval` into floating-point registers using `l.s` or `l.d`;
- writes `fpcsr` to FCSR register `$31` via `ctc1`;
- executes the instruction string, such as `cmp.sle.s` or `cmp.sune.d`;
- reads FCSR back with `cfc1`;
- stores the destination floating-point register to a local integer output slot using `s.s` or `s.d`;
- prints the input bit patterns, output bit pattern, and final FCSR value.

The destination/source/target operands are literal FPU register names passed through macro parameters, mostly cycling through `f0` to `f24` in a diagonal pattern. The instruction mnemonics are string literals concatenated into inline assembly.

## Tested Instruction Groups

Single-precision groups visible in this line range:

- tail of `cmp.sult.s`, continued from the previous chunk;
- complete `cmp.sle.s`;
- complete `cmp.sule.s`;
- complete `cmp.sor.s`;
- complete `cmp.sune.s`;
- complete `cmp.sne.s`.

Double-precision groups visible in this line range:

- `cmp.saf.d`;
- `cmp.sun.d`;
- `cmp.seq.d`;
- `cmp.sueq.d`;
- `cmp.slt.d`;
- `cmp.sult.d`;
- `cmp.sle.d`;
- `cmp.sule.d`;
- `cmp.sor.d`;
- `cmp.sune.d`;
- `cmp.sne.d`.

Each complete group follows the same matrix pattern: for every left operand index `0..11`, the code invokes the compare macro against every right operand index `0..11`, using `flt[]` for `.s` tests and `dbl[]` for `.d` tests. The first destination register for each row advances with the row index, so row `i` starts near `f<i>` and the final row reaches `f22, f23, f24`.

## Control Flow

Control flow is linear and generated-style:

1. Print the current compare instruction name with `printf`.
2. Execute a fixed sequence of 144 macro-expanded inline-assembly tests for that instruction family, except the opening partial `cmp.sult.s` group where the first rows are outside this chunk.
3. Move directly to the next `printf` label and repeat.
4. Close the MIPS ISA revision guard with `#endif`.
5. Return `0` from `main`.

There are no branches, loops, helper calls, or runtime conditionals in this chunk. The apparent nested-loop behavior is unrolled into explicit macro calls.

## State and Data Dependencies

The chunk depends on global raw bit-pattern arrays defined earlier:

- `flt[]`: 12 unsigned 32-bit single-precision encodings, including infinities, signed zero, subnormal-like patterns, quiet/signaling NaN-looking patterns, and finite positive/negative values.
- `dbl[]`: 12 unsigned 64-bit double-precision encodings with analogous special and finite cases.

The chunk also depends on macro-local state:

- `out`: an unsigned integer or unsigned long long receiving the raw destination register bits after the compare.
- `fpcsr`: initialized to `0xC0000`, written to FCSR before each instruction, then overwritten with the post-instruction FCSR readback.

Although the same FPU registers are reused across calls, each macro reloads its own operands and rewrites FCSR before executing the instruction, so test cases are intended to be independent. The inline assembly clobbers the named FPU registers and `"memory"`, reducing compiler reordering around the assembly block.

## External Dependencies

This code depends on:

- a compiler that accepts GCC-style MIPS inline assembly;
- MIPS Release 6 FPU compare instruction mnemonics;
- the assembler accepting register names produced by stringizing macro parameters, such as `$f0`;
- standard C `stdio.h` for `printf`;
- the surrounding build selecting an appropriate MIPS target where `__mips_isa_rev >= 6`.

On non-MIPS-R6 builds, this whole body is excluded by the earlier preprocessor guard, and `main` simply reaches the `return 0` after the `#endif`.

## Risks and Fragility

- The chunk is highly repetitive and manually/unrolled generated. A single transposed operand index, register typo, or missing macro invocation would be hard to spot by inspection.
- The line range starts inside the `cmp.sult.s` section, so analyzing this chunk alone cannot prove that the `cmp.sult.s` single-precision matrix has all 144 cases.
- The compare output is stored with `s.s` or `s.d` into integer-typed storage. This is intentional for raw bit capture but relies on the macro memory operands and sizes matching the selected store instruction.
- The macro reads and writes FCSR for every test. If the assembler, emulator, or Valgrind model handles NaN signaling or FCSR cause/flag bits differently, the printed FCSR values are part of the sensitive expected behavior.
- Since instruction mnemonics are string literals inside inline assembly, compile-time C type checking cannot validate instruction availability or operand form.
- The test volume is large: this chunk alone expands to thousands of inline assembly instructions, increasing compile time and making diffs noisy if regenerated.

## Unresolved Cross-Chunk References

- The opening of `main`, the `#if (__mips_isa_rev >= 6)` guard, and earlier instruction families are outside this chunk.
- The `TEST_CMP_S` and `TEST_CMP_D` macro definitions are outside this chunk and are required to understand side effects and printed output.
- The definitions and intended semantic coverage of `flt[]` and `dbl[]` are outside this chunk.
- The beginning of `cmp.sult.s` is outside this chunk, so the complete single-precision `cmp.sult.s` matrix must be merged with the previous chunk.
- Any expected-output file or harness that consumes the printed lines is not visible here.

