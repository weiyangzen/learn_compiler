# Research: sources/valgrind/none/tests/mips32/mips32_dsp.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ba927b2e1313_0001: lines 1-4043
- chunk_933aba172192_0002: lines 4044-7529

## Synthesized Findings

### chunk_ba927b2e1313_0001 lines 1-4043

# Chunk Research: chunk_ba927b2e1313_0001

Source path: `sources/valgrind/none/tests/mips32/mips32_dsp.c`
Line range: 1-4043

## Scope

This chunk covers the start of `mips32_dsp.c`: a standalone Valgrind `none/tests/mips32` executable for exercising MIPS32 DSP ASE instructions. It includes the global memory fixture, all visible inline-assembly test harness macros, the start of `main`, and all instruction test blocks from `ABSQ_S.PH` through the first part of `MSUBU`. The chunk ends mid-statement at line 4043, inside a `TESTDSPINST_AC_RS_RT_NODSPC("msubu ...")` invocation; the rest of that invocation and the remainder of `main` are outside this chunk.

## APIs and Harness Macros

- External C API: only `<stdio.h>` is included, and all observable behavior is emitted with `printf`.
- Global data: `unsigned int mem[]` has 16 words used by the indexed DSP load macros (`lwx`, `lhx`, `lbux`) and reset by `ppMem`.
- `ppMem(unsigned int* _mem, int _len)` prints four words per row, then restores `_mem[0..15]` to the canonical fixture values. It assumes `_len` is a multiple of four and at least the accessed elements.
- Register-result macros:
  - `TESTDSPINST_RD_RT_DSPC` and `TESTDSPINST_RD_RT_NODSPC` cover `rd, rt` operations, optionally clearing and reading `DSPControl` with mask `0x3f`.
  - `TESTDSPINST_RD_RS_RT_DSPC` and `TESTDSPINST_RD_RS_RT_NODSPC` cover `rd, rs, rt` operations.
  - `TESTDSPINST_RD_RT_SA_*` and `TESTDSPINST_RD_RT_RS_*` cover shift/immediate or variable shift forms used later in the file.
- DSP-control-only and branch macros:
  - `TESTDSPINST_RS_RT_DSPC` executes compare-style instructions whose result is visible in `DSPControl`.
  - `TESTDSPINST_BPOSGE32` writes a POS value to `DSPControl`, branches to a generated label, and reports whether `$rd` was incremented by the fallthrough and label paths.
  - `TESTDSPINST_RDDSPWRDSP` writes and reads `DSPControl` using a supplied mask.
- Accumulator macros:
  - `TESTDSPINST_AC_RS_RT_DSPC` and `TESTDSPINST_AC_RS_RT_NODSPC` initialize one of `$ac0..$ac3` via `mthi`/`mtlo`, execute an accumulator instruction, then read HI/LO, optionally also reading `DSPControl`.
  - `TESTDSPINST_EXT` and `TESTDSPINST_EXTV` initialize accumulator HI/LO and `DSPControl` POS, execute extract/extract-and-decrement forms, and read both the destination register and `DSPControl`.
  - `TESTDSPINST_HILO`, `TESTDSPINST_MTHLIP`, `TESTDSPINST_SHILO`, and `TESTDSP_SHILOV` are helper harnesses for explicit accumulator move and shift operations; some are defined in this chunk but not exercised before line 4043.
- Memory and insertion macros:
  - `TESTDSPINST_INSV` writes POS and SIZE fields into `DSPControl` masks `0x1` and `0x2`, runs `insv`, and prints the resulting target register.
  - `TESTDSPINST_LWX`, `TESTDSPINST_LHX`, and `TESTDSPINST_LBUX` use `mem` as base and a supplied index register as offset, with a `"memory"` clobber.

All macros embed `.set dsp` and hard-code MIPS register names through macro stringification. The macros are statement-like blocks rather than functions, so each invocation expands inline into `main`.

## Control Flow

`main(int argc, char **argv)` begins at line 553. The executable body is gated by `#if (__mips==32) && (__mips_isa_rev>=2)`, so the tests compile only for MIPS32 ISA revision 2 or later. Within the gate, control flow is mostly linear: a section banner is printed, then dozens of macro invocations run deterministic inline assembly cases and print input/output state. There are no loops in `main`; repetition is source-expanded.

The visible test sequence is:

- `ABSQ_S.PH` and `ABSQ_S.W`: unary saturating absolute-value cases, including zero, min negative values such as `0x8000`/`0x80000000`, all-ones, patterned data, and negative decimal literals.
- `ADDQ.PH`, `ADDQ_S.PH`, `ADDQ_S.W`, `ADDSC`, `ADDU.QB`, `ADDU_S.QB`, and `ADDWC`: packed and word additions, saturating and carry-related forms, using broad fixed-vector inputs.
- `BITREV`: no-DSPControl unary bit-reversal cases.
- `BPOSGE32`: branch behavior over different POS values, including `0`, `1`, `32`, larger values, and negative input.
- `CMP.EQ.PH`, `CMP.LT.PH`, `CMP.LE.PH`: signed halfword comparisons that report `DSPControl`.
- `CMPGU.EQ.QB`, `CMPGU.LT.QB`, `CMPGU.LE.QB`: unsigned byte compare-with-register-result forms.
- `CMPU.EQ.QB`, `CMPU.LT.QB`, `CMPU.LE.QB`: unsigned byte compare forms that expose condition results through `DSPControl`.
- `DPAQ_S.W.PH`, `DPAQ_SA.L.W`, `DPAU.H.QBL`, `DPAU.H.QBR`, `DPSQ_S.W.PH`, `DPSQ_SA.L.W`, `DPSU.H.QBL`, and `DPSU.H.QBR`: accumulator dot-product add/subtract families over `$ac0..$ac3`, with initialized HI/LO inputs and selected DSPControl reporting for saturating forms.
- `EXTP`, `EXTPDP`, `EXTPDPV`, and `EXTPV`: bitfield extraction from accumulator state, including POS decrement variants and variable POS forms.
- `EXTR_S.H`, `EXTR.W`, `EXTR_R.W`, `EXTR_RS.W`, `EXTRV_S.H`, `EXTRV.W`, `EXTRV_R.W`, and `EXTRV_RS.W`: accumulator extraction and rounding/saturating variants.
- `INSV`: bitfield insertion into `rt` from `rs` using POS and SIZE fields in `DSPControl`.
- `MADD`, `MADDU`, `MSUB`, and the beginning of `MSUBU`: multiply-add/subtract accumulator forms without DSPControl capture.

`BPOSGE32` is the only visible macro with an internal control-flow branch. It emits a unique-ish label by concatenating the instruction string and `RDval`; because the source uses repeated invocations with distinct `RDval` values in this chunk, label reuse is avoided locally.

## State and Data Model

The test manipulates several layers of MIPS architectural state:

- General-purpose registers named in each macro invocation (`$t0..$t9`, `$v0`, `$v1`, `$a0..$a3`, `$s0`) are initialized from C operands, then copied back to C locals for printing. Caller-saved/callee-saved ABI preservation is intentionally bypassed inside inline assembly by listing the named registers as clobbers.
- `DSPControl` is a central hidden state. Many macros reset it with `wrdsp $zero, 0x3f`; compare and extraction macros then read it back with masks such as `0x3f`, `0x1f`, or `0x1`. `INSV` uses separate writes for POS and SIZE fields.
- HI/LO accumulator pairs `$ac0..$ac3` are initialized per test by `mthi` and `mtlo`. Accumulator tests read them back through `mfhi` and `mflo`.
- `mem` is a fixed 16-word fixture for indexed DSP load tests defined in this chunk. The load macros are defined here, but no `LWX`/`LHX`/`LBUX` test block appears before line 4043.
- C locals are short-lived per macro expansion (`out`, `out_hi`, `out_lo`, `dspCtrl`, etc.) and only exist to carry register/accumulator state into `printf`.

The test data is mostly hand-written 32-bit constants chosen to hit boundary conditions: zero, `0xffffffff`, `0x80000000`, `0x7fffffff`, paired halfword extremes, packed byte equality/ordering patterns, carry/saturation-sensitive values, and pseudo-random-looking coverage vectors. Some expressions use signed decimal literals and `(1<<31)+...`, which intentionally feed bit patterns through C integer expression rules before assembly operands receive them.

## Dependencies

- Requires a MIPS compiler/assembler that supports `.set dsp` and MIPS DSP ASE mnemonics such as `absq_s.ph`, `dpaq_s.w.ph`, `extpdpv`, `insv`, `madd`, and `msubu`.
- Requires predefined compiler macros `__mips` and `__mips_isa_rev`; the visible executable test body is conditional on `__mips == 32` and ISA revision at least 2.
- Depends on GCC-compatible extended inline assembly syntax, operand constraints like `"=&r"`, register clobber names such as `"t0"`/`"t1"`, and stringification of macro register parameters.
- Depends on MIPS DSP accumulator register syntax (`$ac0` through `$ac3`) and `mthi`/`mtlo`/`mfhi`/`mflo` forms that name accumulator registers.
- Depends on Valgrind's test infrastructure outside this file to compile, run under the target emulator/backend, and compare the printed output against expected results.

## Risks and Edge Cases

- The chunk is architecture-specific and will not assemble on non-MIPS toolchains or on MIPS configurations without DSP ASE support.
- Inline assembly has dense clobber lists but no condition-code abstraction; correctness depends on the compiler honoring named MIPS register clobbers exactly.
- Several macros write or read `DSPControl` masks selectively. If a previous instruction leaves unrelated DSPControl bits live, a macro that does not fully clear/read the same mask could produce order-sensitive output. Most DSPControl-reporting macros clear with `0x3f`, but `INSV`, `MTHLIP`, `PICK`, and branch helpers use narrower masks by design.
- `TESTDSPINST_BPOSGE32` manufactures labels from macro arguments. This works for the current repeated `RDval` set, but adding duplicate `RDval` values for the same instruction in one assembly unit could create duplicate labels.
- `ppMem` assumes the supplied memory has at least 16 elements when resetting and that `_len` permits groups of four when printing; misuse would read/write out of bounds. In this chunk, no caller is visible.
- `TESTDSPINST_INSV` prints `_size >> 7`, reflecting the encoded SIZE field rather than the raw size argument. This is intentional-looking but easy to misread when comparing reports to source inputs.
- Expressions like `(1<<31)+1` may be implementation-sensitive in standard C because shifting into the sign bit of a signed `int` is undefined. In practice this test relies on the target compiler producing the intended 32-bit bit pattern.
- The line range ends inside a macro invocation at line 4043. Any parser or research merge must treat this chunk as syntactically incomplete even though the source file is complete.

## Unresolved Cross-Chunk References

- The remainder of the `MSUBU` test block starts at line 4044, so the complete unsigned multiply-subtract coverage and its final printed cases are in the next chunk.
- The closing `#endif`, `return` behavior if any, and remaining instruction families after `MSUBU` are outside this chunk.
- The defined harnesses for indexed loads, HI/LO moves, `mthlip`, `pick`, `raddu.w.qb`, `rddsp`/`wrdsp`, immediate reads, `shilo`, and shift-by-register forms are only partially or not visibly exercised before line 4043; their call sites must be resolved in later chunks.
- Expected output files, build rules, and Valgrind test metadata are not visible here, so this chunk only describes the generated runtime trace shape, not the canonical expected results.


### chunk_933aba172192_0002 lines 4044-7529

# Chunk Research: chunk_933aba172192_0002

Source path: `sources/valgrind/none/tests/mips32/mips32_dsp.c`

Line range: 4044-7529

## Scope

This chunk is the tail of `main()` for the MIPS32 DSP ASE standalone test program. It is inside the compile-time guard `#if (__mips==32) && (__mips_isa_rev>=2)` that begins before this chunk, and it closes that guard at line 7526 before returning `0`. The code is not a library surface; its externally visible behavior is process output from a long sequence of inline-assembly instruction probes.

The chunk begins mid-section with final `msubu` accumulator tests from the previous chunk, then covers these printed test groups: `MAQ_S.W.PHR`, `MAQ_SA.W.PHR`, `MAQ_S.W.PHL`, `MAQ_SA.W.PHL`, `MTHI, MTLO, MFHI, MFLO`, `MODSUB`, `MTHLIP`, `MULEQ_S.W.PHL`, `MULEQ_S.W.PHR`, `MULEU_S.PH.QBL`, `MULEU_S.PH.QBR`, `MULQ_RS.PH`, `MULSAQ_S.W.PH`, `MULT`, `MULTU`, `PACKRL.PH`, `PICK.QB`, `PRECEQ.W.PHL`, `PICK.PH`, `PRECEQ.W.PHR`, `PRECEQU.*`, `PRECEU.*`, `PRECRQ.*`, `PRECRQ_RS.PH.W`, `PRECRQU_S.QB.PH`, `RADDU.W.QB`, `RDDSP/WRDSP`, `REPL.*`, `REPLV.*`, `SHILO`, `SHILOV`, `SHLL*`, `SHRA*`, `SHRAV*`, `SHRL*`, `SUBQ*`, and `SUBU*`.

## APIs and Harness Macros

The chunk is implemented almost entirely as invocations of file-local `TESTDSPINST_*` macros defined earlier in the file. The macros compile MIPS DSP instructions via GCC inline assembly, seed input registers/accumulators/DSPControl, execute one instruction or a short setup sequence, read outputs, and print a normalized record.

Macro families used here:

- `TESTDSPINST_AC_RS_RT_DSPC` and `TESTDSPINST_AC_RS_RT_NODSPC`: accumulator tests for `$ac0`-`$ac3`; seed HI/LO with `mthi`/`mtlo`, move `RS`/`RT` inputs, execute multiply/add/subtract instructions, and optionally read DSPControl with `rddsp`.
- `TESTDSPINST_RD_RS_RT_DSPC` and `TESTDSPINST_RD_RS_RT_NODSPC`: three-register ALU/packing/shift/subtract tests; seed two source GPRs and read one destination GPR, optionally clearing and reading DSPControl.
- `TESTDSPINST_RD_RT_NODSPC`, `TESTDSPINST_RD_RT_SA_DSPC`, `TESTDSPINST_RD_RT_SA_NODSPC`, `TESTDSPINST_RD_RT_RS_DSPC`, and `TESTDSPINST_RD_RT_RS_NODSPC`: unary, immediate-shift, and variable-shift forms.
- `TESTDSPINST_HILO`, `TESTDSPINST_MTHLIP`, `TESTDSPINST_SHILO`, and `TESTDSP_SHILOV`: accumulator-specific helpers around HI/LO access, MTHLIP position state, and accumulator shifts.
- `TESTDSPINST_PICK`: runs a compare instruction first to populate DSP condition bits, then executes `pick.qb` or `pick.ph`.
- `TESTDSPINST_RADDU_W_QB`, `TESTDSPINST_RDDSPWRDSP`, and `TESTDSPINST_RD_IMM_NODSPC`: specialized helpers for byte reduction, DSPControl read/write masks, and immediate replication.

No new C functions, global variables, structs, or exported symbols are defined in this chunk.

## Control Flow

Control flow is linear. Each section prints a banner with `printf("-------- ... --------\n")`, then executes a fixed table of macro calls. There are no loops, branches, data-dependent decisions, or early exits in the chunk itself. The only control boundary visible here is the closing `#endif` for the MIPS32/MIPS ISA revision guard, followed by `return 0`.

The test order matters for output comparison because stdout is the observable test artifact. Within each macro invocation, control briefly enters inline assembly; some helpers also execute setup instructions such as `wrdsp`, `mthi`, `mtlo`, comparison instructions, or `rddsp` before printing.

## State and Data

The chunk uses immediate constants as test vectors. Inputs include signed-looking values, boundary patterns, all-ones/all-zeroes, halfword/byte lane patterns, and values intended to exercise saturation, rounding, carry/borrow, DSPControl condition bits, and accumulator HI/LO behavior.

State touched by the inline assembly includes:

- General-purpose registers named in macro arguments, mostly `$t0` through `$t9`.
- DSP accumulators `$ac0` through `$ac3` for multiply/accumulate and HI/LO sections.
- DSPControl via `wrdsp`/`rddsp`, with masks such as `0x3f`, `0x1f`, and specific masks in the `RDDSP/WRDSP` section.
- Compiler-visible local temporaries inside macros such as `out`, `out_hi`, `out_lo`, and `dspCtrl`.

The helpers generally reset the relevant destination register, accumulator, or DSPControl field before each test, so tests are intended to be independent. `PICK.*` intentionally depends on condition bits produced by the immediately preceding compare inside the same macro.

## Dependencies

This chunk depends on:

- Earlier macro definitions in `mips32_dsp.c`, including all `TESTDSPINST_*` helpers listed above.
- A compiler/assembler that accepts MIPS DSP ASE syntax under `.set dsp`.
- Target preprocessor definitions where `__mips == 32` and `__mips_isa_rev >= 2`; otherwise the guarded body is omitted and `main()` just returns `0`.
- Runtime execution on hardware, an emulator, or Valgrind support capable of executing these MIPS32 DSP instructions and exposing the expected DSPControl/accumulator behavior.
- `stdio.h` for `printf`.

The chunk does not use the file's global `mem` array or `ppMem()` directly; memory-oriented tests are outside this line range.

## Risks and Edge Cases

- The code is highly repetitive and table-like. A single wrong immediate, register name, accumulator name, DSPControl expectation, or section label can silently weaken coverage or change golden output.
- Inline assembly clobber lists are hand-maintained by macro definitions outside this chunk. Any mismatch between the instruction string and listed registers can confuse the compiler around register allocation.
- Some tests intentionally use destination/source register aliasing, for example `$t0, $t8, $t0`, to exercise architectural alias behavior. These cases are more sensitive to macro constraints and clobbers.
- DSPControl-sensitive tests assume each macro clears or seeds the relevant control fields before executing. If an earlier macro definition changes reset semantics, many sections in this chunk may become order-dependent.
- The chunk ends the architecture guard. If future edits insert tests after line 7526, they would run even on non-MIPS32/non-rev2 builds unless the guard is extended.
- Expected behavior for saturated, rounded, packed, and accumulator instructions is encoded only as printed outputs, not as assertions in this C file. Correctness likely depends on an external expected-output file or test harness comparison.

## Unresolved Cross-Chunk References

- The chunk starts at line 4044 in the middle of the `MSUBU` test group. The banner and first vectors for that group are in the previous chunk.
- `main()` and the opening `#if (__mips==32) && (__mips_isa_rev>=2)` begin before this chunk. Earlier chunks define all macros and contain the first instruction groups.
- The semantics of `TESTDSPINST_*` macros are inferred from earlier definitions, but exact maintenance implications belong to the chunk containing those macro definitions.
- External expected-output files, build rules, and Valgrind test registration are not visible in this chunk, so the consumer that validates stdout remains unresolved here.

