# Research: sources/valgrind/none/tests/mips32/mips32_dspr2.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9aa577ed5ce5_0001: lines 1-4121
- chunk_f77d45bfed94_0002: lines 4122-4683

## Synthesized Findings

### chunk_9aa577ed5ce5_0001 lines 1-4121

# Chunk Research: chunk_9aa577ed5ce5_0001

Source path: `sources/valgrind/none/tests/mips32/mips32_dspr2.c`
Line range: 1-4121

## Scope

This chunk contains the file header, global test data, all visible macro-based inline-assembly test harnesses, and the first 3,576 lines of `main`. The chunk ends inside the `SHRLV.PH` test block; the remainder of that block, the rest of `main`, the closing `#endif`, and `return 0` are in a later chunk.

The source is a Valgrind `none/tests/mips32` standalone C test program for MIPS32 DSP ASE revision 2 instructions. It is not a library-style implementation: the "APIs" are preprocessor macros that expand into inline MIPS assembly, run one instruction or a small instruction sequence, and print observed register/DSPControl state.

## APIs And Harnesses

- `mem[]` is a global 16-word unsigned int data fixture used by indexed-load DSP instructions. In this chunk it is defined and resettable, but the visible `main` range does not call the load macros.
- `ppMem(unsigned int* _mem, int _len)` prints memory four words at a time and then restores the first 16 words of `_mem` to the global fixture values. This is a helper for tests that mutate memory, but no visible call appears in this chunk.
- `TESTDSPINST_RD_RT_DSPC` initializes destination and source GPRs, clears DSPControl with `wrdsp $zero, 0x3f`, executes a two-register instruction, reads destination and DSPControl, and prints them.
- `TESTDSPINST_RD_RT_NODSPC` is the same single-source/register-destination pattern without DSPControl capture.
- `TESTDSPINST_RD_RT_RS_NODSPC` hard-wires `$t0/$t1/$t2` for variable-shift style operations and prints output plus RT/RS inputs.
- `TESTDSPINST_RD_RS_RT_DSPC` and `TESTDSPINST_RD_RS_RT_NODSPC` cover three-register GPR operations, with or without DSPControl capture.
- `TESTDSPINST_RS_RT_DSPC` checks instructions whose observable result is DSPControl only.
- `TESTDSPINST_AC_RS_RT_DSPC` and `TESTDSPINST_AC_RS_RT_NODSPC` seed HI/LO accumulator state, execute accumulator operations, then read HI/LO and optionally DSPControl.
- `TESTDSPINST_EXT`, `TESTDSPINST_EXTV`, `TESTDSPINST_INSV`, `TESTDSPINST_MTHLIP`, `TESTDSPINST_PICK`, `TESTDSPINST_RADDU_W_QB`, `TESTDSPINST_RDDSPWRDSP`, `TESTDSPINST_RD_IMM_NODSPC`, `TESTDSPINST_SHILO`, `TESTDSP_SHILOV`, `TESTDSPINST_RD_RT_SA_DSPC`, `TESTDSPINST_RD_RT_SA_NODSPC`, and `TESTDSPINST_RT_RS_SA_NODSPC` are defined here for later or visible instruction families. Some are not exercised before line 4121.
- `TESTDSPINST_LWX`, `TESTDSPINST_LHX`, and `TESTDSPINST_LBUX` use `mem` and have `"memory"` clobbers. They are defined in this chunk but not invoked in the visible line range.

All macro bodies include `.set dspr2`, so the assembler is explicitly put into DSP revision 2 mode for each inline assembly block. Most macros are statement-like blocks, not `do { ... } while (0)` wrappers.

## Control Flow

`main` starts at line 546 and wraps all visible instruction tests in:

```c
#if (__mips==32) && (__mips_isa_rev>=2)
```

When the compile target is not MIPS32 ISA revision 2 or newer, the visible test body is excluded. The closing preprocessor directive is outside this chunk.

Inside the guarded body, control flow is linear. Each `printf("-------- NAME --------\n")` header introduces a sequence of macro invocations for one instruction family. There are no loops in `main`; coverage breadth is created by repeated explicit test vectors. The chunk covers these sections:

- `ABSQ_S.QB`
- `ADDQH.PH`, `ADDQH_R.PH`, `ADDQH.W`, `ADDQH_R.W`
- `ADDU.PH`, `ADDU_S.PH`, `ADDUH.QB`, `ADDUH_R.QB`
- `APPEND`, `BALIGN`
- `CMPGDU.EQ.QB`, `CMPGDU.LT.QB`, `CMPGDU.LE.QB`
- `DPA.W.PH`, `DPAQX_S.W.PH`, `DPAQX_SA.W.PH`, `DPAX.W.PH`
- `DPS.W.PH`, `DPSQX_S.W.PH`, `DPSQX_SA.W.PH`, `DPSX.W.PH`
- `MUL.PH`, `MUL_S.PH`, `MULQ_S.PH`, `MULQ_RS.W`, `MULQ_S.W`, `MULSA.W.PH`
- `PRECR.QB.PH`, `PRECR_SRA.PH.W`, `PRECR_SRA_R.PH.W`
- `PREPEND`
- `SHRA.QB`, `SHRA_R.QB`, `SHRAV.QB`, `SHRAV_R.QB`
- `SHRL.PH`
- beginning of `SHRLV.PH`, ending at a partial macro invocation on line 4121

## State And Data Flow

State is mostly held in architectural registers during each macro expansion:

- GPR inputs are moved from C operands into explicit MIPS registers such as `$t0` through `$t8`.
- Destination registers are often initialized to `0` or `0xdeadbeef` before the instruction under test to make output changes visible.
- DSPControl is cleared with `wrdsp $zero, 0x3f` before tests that care about carry/overflow/saturation/condition bits, then sampled with `rddsp`.
- Accumulator tests seed `$ac0` through `$ac3` via `mthi` and `mtlo`, execute the instruction, then read back HI/LO via `mfhi` and `mflo`.
- The visible `main` does not store expected results or compare against known-good values; it prints observed outputs. Correctness is presumably checked by Valgrind test expected-output files or by external diff harnesses.
- Input values are broad edge-case vectors: zero, all ones, sign-bit patterns, `0x8000/0x7fff` halfword boundaries, repeated byte patterns, saturation-like values, and pseudo-random hex values.

The only persistent C-level mutable state in this chunk is `mem[]`, but none of the visible test sections mutate it. `ppMem` can restore it after memory tests in later chunks.

## Dependencies

- Requires `<stdio.h>` for `printf`.
- Requires a compiler accepting GNU C inline assembly, stringized register names, early-clobber output constraints, explicit MIPS register clobbers, and MIPS DSP ASEr2 mnemonics.
- Requires target macros `__mips` and `__mips_isa_rev` for conditional compilation.
- Requires MIPS assembler support for `.set dspr2`, DSPControl instructions (`wrdsp`, `rddsp`), accumulator registers (`$ac0`-`$ac3`), and DSP instruction mnemonics.
- Runtime behavior depends on MIPS32 DSP ASEr2 hardware or an emulator/Valgrind target implementing those instructions.
- The printed output format is part of the test contract; downstream `.stdout.exp` style files or Valgrind test harnesses likely depend on exact section names and field formatting.

## Risks And Edge Cases

- The macros are not wrapped in `do { ... } while (0)`, so they are safe as standalone statements in this file but fragile if reused inside conditional statements without braces.
- Inline assembly clobbers are manually listed. Missing clobbers or register aliasing mistakes would create compiler-dependent miscompilations, especially because fixed `$t*` registers are used in several macros.
- Some macros pass visible parameters that are only printed, not used by the assembly operand list. For example immediate or shift-size parameters are embedded in the instruction string itself and separately printed for readability.
- `TESTDSP_SHILOV` appears suspicious in this chunk: it moves `LOval` into `$RS` but executes `mtlo $t1, $ac`, while `$t1` is not listed as initialized or clobbered in that macro body. This macro is not invoked in the visible range, but it is a risk for later chunks.
- `ppMem` assumes `_len` is a multiple of 4 and at least 16 when restoring fixture values. Passing a shorter buffer would write past the caller-provided range.
- Several test expressions use signed arithmetic or large constants such as `(1<<31)+1`; depending on compiler diagnostics and integer rules, these can rely on implementation-defined behavior for signed overflow before conversion.
- The chunk boundary cuts a macro invocation: line 4121 is the continuation line for a `TESTDSPINST_RD_RS_RT_NODSPC("shrlv.ph ...")` call that began at line 4120. Interpreting this chunk in isolation is not syntactically complete.

## Unresolved Cross-Chunk References

- The rest of `SHRLV.PH` begins at line 4122 and continues outside this chunk.
- Later sections after line 4121 are needed to finish the instruction coverage and close the guarded `main` body.
- The `#endif` for the MIPS32/DSPR2 guard and `return 0` are outside this chunk.
- Several helper macros defined here are probably used only after line 4121, including memory-load, insert/extract, branch, DSPControl-only, HI/LO transfer, and shift-accumulator harnesses.
- Expected-output files and build/test metadata are not visible in this source chunk; they are required to know which printed values are treated as pass/fail or as regression baselines.


### chunk_f77d45bfed94_0002 lines 4122-4683

# Chunk Research: chunk_f77d45bfed94_0002

Source path: `sources/valgrind/none/tests/mips32/mips32_dspr2.c`

Line range: 4122-4683

## Scope

This chunk is the final portion of `main()` in the MIPS32 DSP ASE revision 2 standalone test program. It begins inside the already-open `SHRLV.PH` test group, then covers the complete groups for:

- `SUBQH.PH`
- `SUBQH_R.PH`
- `SUBQH.W`
- `SUBQH_R.W`
- `SUBU.PH`
- `SUBU_S.PH`
- `SUBUH.QB`
- `SUBUH_R.QB`

The chunk ends the compile-time MIPS feature guard with `#endif`, then returns `0` from `main()`.

## APIs And Harness Macros

The visible code does not define new C APIs. It is a sequence of calls to previously defined test macros that expand into inline MIPS assembly and diagnostic `printf()` output.

Primary macro dependencies visible in this chunk:

- `TESTDSPINST_RD_RS_RT_NODSPC(instruction, RSval, RTval, RD, RS, RT)` is used for `shrlv.ph`, all `subqh*` variants, and all `subuh*` variants. It initializes destination register `RD` to zero, moves the two input values into the named source registers, emits `.set dspr2`, executes the literal instruction string, moves the destination register into a C `out` variable, and prints `instruction`, `RSval`, `RTval`, and `out`.
- `TESTDSPINST_RD_RS_RT_DSPC(instruction, RSval, RTval, RD, RS, RT)` is used for `subu.ph` and `subu_s.ph`. It additionally clears DSPControl via `wrdsp $zero, 0x3f` before the instruction and reads DSPControl via `rddsp %1, 0x3f` after execution, then prints the result and DSP control word.
- All instruction strings include explicit architectural registers such as `$t0`, `$t1`, `$t2`, `$t3`, `$t4`, `$t5`, `$t6`, `$t7`, and `$t8`; the macro parameters repeat these register names as tokens so GCC knows which registers are clobbered.

The macro-expanded assembly relies on the assembler accepting `.set dspr2` and the target compiler exposing MIPS register names in inline assembly. This file is therefore not portable C; it is a target-specific instruction validation program.

## Control Flow

Control flow in this chunk is linear and deterministic:

1. Continue the `SHRLV.PH` group that started before line 4122, executing the remaining variable logical right shift tests for packed halfwords.
2. Print a section banner for each later instruction family using `printf("-------- ... --------\n")`.
3. For each banner, run a fixed table of inline-assembly test cases over repeated operand patterns.
4. For most groups, record only the resulting destination register value.
5. For `SUBU.PH` and `SUBU_S.PH`, record both the destination register and DSPControl state, because unsigned subtract and saturating unsigned subtract can affect DSP condition/overflow bits.
6. Close the `#if (__mips==32) && (__mips_isa_rev>=2)` block opened near the start of `main()`.
7. Return `0`.

There are no loops or branches in this chunk. The high volume of tests is produced by manual macro invocation rather than data-driven iteration.

## State And Data Flow

The only persistent C-level state touched by the visible code is temporary state inside macro expansions:

- `out` holds the destination register value copied back from the inline assembly.
- `dspCtrl` is created only by the DSPControl-aware macro used for `subu.ph` and `subu_s.ph`.
- `RSval` and `RTval` are immediate constants passed through C input operands into the chosen MIPS registers.

Architectural state affected inside each macro expansion:

- General-purpose MIPS temporary registers named in each test are loaded with inputs and clobbered.
- Destination registers are initialized to zero before each instruction so stale register contents do not influence results.
- For DSPControl-aware tests, DSPControl is reset before each instruction and read back afterward.
- For no-DSPControl tests, DSPControl is neither reset nor sampled by the macro. These tests assume either the instruction does not set visible DSPControl bits relevant to the expected output, or that this file is only comparing printed output against reference logs where DSPControl is intentionally omitted.

Operand coverage emphasizes boundary and pattern values: zero, all ones, sign-bit boundaries such as `0x80000000` and `0x7fffffff`, packed alternating byte/halfword patterns such as `0xaaaaaaaa`/`0x55555555`, and pseudo-random mixed values. The same operand table is reused across several instruction families to make differences in instruction semantics visible in output.

## Instruction Groups

### `SHRLV.PH`

Lines 4122-4151 finish the `SHRLV.PH` group. The group started before this chunk, so this chunk only includes the tail cases. Each test uses `TESTDSPINST_RD_RS_RT_NODSPC`, with the shift amount coming from one source register rather than an immediate shift amount. The output is the packed halfword logical right shift result copied from the named destination register.

### `SUBQH.PH` And `SUBQH_R.PH`

Lines 4153-4283 test halving subtract on packed halfwords, first without rounding and then with rounding. Both groups use the no-DSPControl macro, so the observed contract for these tests is destination register output only.

The `_R` form reuses the same operand patterns as the non-rounding form, making output differences attributable to rounding behavior rather than test data differences.

### `SUBQH.W` And `SUBQH_R.W`

Lines 4285-4415 repeat the halving subtract coverage for word-width operands, again with non-rounding and rounding variants. These are also destination-output-only tests. Reusing the same values as the packed halfword groups helps expose whether the instruction is treating the operands as full words rather than packed lanes.

### `SUBU.PH` And `SUBU_S.PH`

Lines 4417-4547 test unsigned packed-halfword subtract and saturating unsigned packed-halfword subtract. These use `TESTDSPINST_RD_RS_RT_DSPC`, so each test resets DSPControl before execution and prints the post-instruction DSPControl value.

The distinction is important: `SUBU.PH` and especially `SUBU_S.PH` may report borrow/saturation/overflow-related effects through DSPControl. This chunk therefore exercises both numeric destination output and control-register side effects.

### `SUBUH.QB` And `SUBUH_R.QB`

Lines 4549-4679 test unsigned halving subtract on packed bytes, without and with rounding. Both groups use no-DSPControl reporting and reuse the same operand table. The byte-lane nature of these instructions makes the repeated bit patterns especially relevant, because values such as `0xffffffff`, `0xaaaaaaaa`, and `0x55555555` exercise all lanes at once.

## Dependencies

This chunk depends on earlier file content for:

- `#include <stdio.h>` for `printf()`.
- Macro definitions for all `TESTDSPINST_*` helpers.
- The opening of `main(int argc, char **argv)`.
- The opening compile-time guard `#if (__mips==32) && (__mips_isa_rev>=2)`.
- The beginning of the `SHRLV.PH` test section, including its banner and initial test cases.

External dependencies:

- GCC-compatible inline assembly syntax.
- A MIPS32 target with ISA revision at least 2 and DSP ASE revision 2 assembler support.
- Runtime execution under real hardware, simulator, or Valgrind MIPS support capable of executing these DSP instructions.
- Reference-output infrastructure outside this chunk, likely Valgrind test expected-output files or harness rules, to decide whether the printed values are correct.

## Risks

- The chunk starts mid-section at line 4122. A merged report must connect these tail `SHRLV.PH` cases to the section banner and earlier test cases in the previous chunk.
- The macro calls encode registers both in instruction strings and macro parameters. If the two ever disagree, the inline assembly clobber list and printed register semantics can become misleading. No mismatch is visible in this chunk.
- DSPControl is sampled only for `SUBU.PH` and `SUBU_S.PH`. If any of the no-DSPControl instruction families also affect DSPControl in a way that the test suite should verify, this chunk will not detect it.
- The manual repetition creates maintenance risk: operand tables are copied across instruction groups, so accidental omissions or one-off value changes are hard to spot without generated comparisons.
- The code is guarded by `#if (__mips==32) && (__mips_isa_rev>=2)`, but DSP ASE availability is asserted through assembler directives and instruction use rather than a separate C preprocessor feature test in this chunk.
- Inline assembly uses hard-coded temporary registers and clobbers. This is appropriate for an architecture test, but it depends on the compiler honoring the clobber list and on no hidden ABI assumptions being violated.

## Unresolved Cross-Chunk References

- The `SHRLV.PH` group begins before line 4122; the banner and initial cases are outside this chunk.
- The macro definitions are outside this chunk and must be included in any full-file understanding of output format and state reset behavior.
- The `main()` opening and most prior instruction families are outside this chunk.
- The expected-output files, build rules, and Valgrind test harness metadata are not visible here, so this chunk cannot confirm how printed output is normalized or compared.
- The compile-time guard begins before this range; this chunk only closes it at line 4680.

