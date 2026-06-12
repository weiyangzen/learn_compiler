# Research: sources/valgrind/none/tests/arm/v6intThumb.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_35d0a7e8b48f_0001: lines 1-4026
- chunk_c6f2f74cc6a0_0002: lines 4027-6664

## Synthesized Findings

### chunk_35d0a7e8b48f_0001 lines 1-4026

# Chunk Research: chunk_35d0a7e8b48f_0001

Source: `sources/valgrind/none/tests/arm/v6intThumb.c`
Line range: 1-4026

## Scope

This chunk covers the prologue and first 4026 lines of a Valgrind ARM Thumb instruction exerciser. It defines the inline-assembly test harness, an inactive historical `old_main`, and the first large part of the live `main`. The live range starts with 16-bit Thumb data-processing tests, then moves into 32-bit Thumb-2 immediate and shifted-register arithmetic/logical tests. The chunk ends inside the active `AND{S}.W Rd, Rn, Rm, {shift}` test group, so `main` is not complete in this chunk.

## APIs And Entry Points

- `gen_cvin(int cvin)` maps a small carry/overflow selector into CPSR flag bits. It always sets the N and Z input bits and conditionally sets C and V from `cvin & 2` and `cvin & 1`.
- Macro APIs form the real test framework:
  - `TESTINST1` and `TESTINST1x` run one-register instructions, optionally initializing the destination register first.
  - `TESTINST2` and `TESTINST2x` run two-register or register-plus-immediate forms; `TESTINST2` initializes the destination to `0x55555555` before executing so partial writes are visible.
  - `TESTINST3` and `TESTINST4` initialize two or three source registers, execute the instruction string, read a destination register, read CPSR, and print inputs plus observed result.
  - `TESTINST4_2OUT` supports instructions with two destination registers, such as long multiply/accumulate forms.
  - `TESTINSTPCMISALIGNED`, `TESTINSTPCMISALIGNED_2OUT`, and `TESTINSTPCMISALIGNED_DWORDOUT` build inline literal pools after a Thumb instruction and check PC-relative/misaligned literal loads, including VFP `vldr d0`.
  - `NOCARRY`, `TESTCARRY`, and `TESTCARRYEND` wrap tests with either one `cv = 0` case or four CPSR C/V input combinations.
- `old_main(void)` is a static helper containing older ARM/Thumb tests, but it is not called by the live `main` in this chunk.
- `main(void)` is the live entry point. Within this line range it exercises:
  - 16-bit Thumb `cmp`, `cmn`, `tst`, `negs`, `mvns`, `orrs`, `ands`, `eors`, `muls`, `bics`, `adcs`, `sbcs`, zero/sign extension, variable shifts/rotates, high-register `add`/`cmp`/`mov`, small-immediate add/sub/cmp/mov, and immediate shifts.
  - 32-bit Thumb-2 immediate forms for `add/adds`, `addw`, `cmp`, `cmn`, `tst`, `teq`, `sub/subs`, `subw`, `rsb/rsbs`, `adc/adcs`, `sbc/sbcs`, `and/ands`, `orr/orrs`, `eor/eors`, `bic/bics`, and `orn/orns`.
  - 32-bit shifted-register forms for `add/adds`, `sub/subs`, `rsb/rsbs`, `adc/adcs`, `sbc/sbcs`, and the beginning of `and/ands`.

## Control Flow

- Execution is mostly straight-line generated C/assembly. Each printed heading marks a group, followed by repeated macro invocations over chosen operand values and CPSR inputs.
- Each test macro expands to a scoped block with local `out`/`cpsr` variables, inline `__asm__ volatile`, and a `printf`.
- The inline assembly flow is consistent:
  - Set CPSR flags with `msr cpsr_fs, gen_cvin(...)`.
  - Move C operands into named ARM registers.
  - Execute the instruction string passed to the macro.
  - Move the observed destination register(s) back to C variables.
  - Read CPSR with `mrs`.
  - Print the instruction text, relevant input values, output value(s), masked CPSR bits, and decoded `N/Z/C/V` flag characters.
- The `TESTCARRY` loops multiply coverage by four for C/V input combinations. Many arithmetic and logical groups use this even where some operations ignore incoming carry, so the output documents flag preservation behavior.
- Several blocks in `old_main` are disabled with `#if 0`, including ROR/barrel-shifter variants, flag-setting multiply variants, long accumulate variants, some extension variants, and PLD/PLDW smoke tests.
- A disabled `#if 0` placeholder block in live `main` contains fake `xxx/xxxs.w` shifted-register tests. It is intentionally not compiled, then live execution resumes with `AND{S}.W`.

## State And Data Model

- There is no persistent application state. State is CPU architectural state controlled and sampled per test case:
  - general-purpose registers selected by macro arguments, most often `r0`-`r3` and later `r1`-`r3`;
  - high registers such as `r5`, `r9`, and `r12` for high-register Thumb encodings;
  - CPSR flag bits, especially N, Z, C, and V;
  - VFP scalar registers `s0`/`s1` through `d0` in the PC-relative `vldr` helper.
- Operand data is literal `unsigned int` test vectors embedded directly at macro call sites. Values cover zero, one, all ones, sign-bit boundaries (`0x80000000`, `0x7fffffff`), selected constants (`0x31415927`, `0x27181728`, `0x97181728`), and immediate encoding edge cases.
- For shifted-register 32-bit groups, the data model is a cross-product of:
  - flag-setting and non-flag-setting variants;
  - shift kinds `lsl`, `lsr`, `asr`;
  - shift amounts `0`, `1`, `15`, and `31`;
  - arithmetic edge-case operand pairs.
- Output is the observable contract: formatted text on stdout is the expected comparison surface for the Valgrind test.

## Dependencies

- C library dependency is only `<stdio.h>` for `printf`.
- The code depends heavily on GCC/Clang-style GNU C inline assembly, macro stringification, register clobbers, and ARM-specific assembler syntax.
- Build target is ARM Thumb/Thumb-2 with instructions suitable for Cortex-A8/ARMv6T2-or-newer style integer coverage. The file header suggests `gcc -O -g -Wall -mcpu=cortex-a8`.
- The inline assembly uses privileged/special-register instructions such as `msr cpsr_fs` and `mrs cpsr`, `.thumb`, `.syntax unified`, `.align`, local labels, literal `.word` data, and VFP `vmov`/`vldr`.
- The file is part of Valgrind's `none/tests/arm` test corpus, so external test harness expectations, reference output files, and build-system conditionals are outside this chunk.

## Risks And Edge Cases

- The macros clobber hard-coded registers named by macro parameters. Any compiler constraint mistake can corrupt live compiler temporaries; early-clobber outputs and explicit clobber lists are essential here.
- `TESTINST3` is also used for compare/test instructions that do not write a normal destination. Those calls pass a "fake" destination register to read back after execution; consumers must not interpret `rd` as a compare result for those instructions.
- `gen_cvin` always sets input N and Z, so tests focus on how instructions overwrite or preserve flags from a non-neutral starting CPSR state. This is intentional but can surprise readers expecting all flags to start clear.
- `msr cpsr_fs` and CPSR flag manipulation may not be accepted or behave identically in every ARM execution mode/toolchain configuration.
- PC-relative misalignment helpers depend on assembler layout, `.align` behavior, Thumb state, local label uniqueness through macro-provided labels, and the literal pool contents embedded in the macro.
- The disabled `old_main` still contributes compile-time macro coverage and maintenance burden, but its behavioral output is irrelevant unless called later or manually re-enabled.
- Many tests use signed-looking constants such as `-1` as `unsigned int` operands. The intent is bit-pattern testing, not C signed arithmetic.
- The chunk boundary interrupts an active `TESTCARRY` loop in `AND{S}.W`; analyzing this chunk alone cannot determine where that loop ends or what following logical groups execute.

## Unresolved Cross-Chunk References

- Lines after 4026 continue the active `AND{S}.W Rd, Rn, Rm, {shift}` group. The `TESTCARRYEND` for that group, later test groups, and `main`'s final `return` are outside this chunk.
- Because `main` is incomplete here, the complete stdout sequence and final coverage of Thumb-2 logical/bit-manipulation/multiply/reversal/no-op tests must be confirmed in later chunks.
- External Valgrind test metadata, expected-output baselines, and makefile/platform gating are not visible in this source chunk.
- The exact reason some blocks are disabled with `#if 0` is only partially inferable from nearby comments; any historical bug references or architecture-support rationale are outside this chunk.


### chunk_c6f2f74cc6a0_0002 lines 4027-6664

# Chunk Research: chunk_c6f2f74cc6a0_0002

Source path: `sources/valgrind/none/tests/arm/v6intThumb.c`  
Line range: 4027-6664

## Scope And Context

This chunk is the tail of a large ARM Thumb/V6 integer instruction test source. It starts inside an already-open `TESTCARRY` block for `AND{S}.W Rd, Rn, Rm, {shift}` and continues through the end of `main`, ending with `return 0;` and the closing brace. The visible code is not organized as callable helper APIs; it is a linear test driver built from macros defined earlier in the file.

The chunk exercises instruction encodings and flag behavior by invoking `TESTINST1`, `TESTINST2`, `TESTINST3`, `TESTINST4`, and `TESTINST4_2OUT` with inline assembly strings and operand seed values. Most sections print a banner with `printf`, then emit many macro calls whose generated inline assembly runs the instruction and prints register and CPSR outcomes. The visible final two direct inline assembly statements execute `nop` and `nop.w` with `memory` and `cc` clobbers.

## APIs And Macro Use

- `TESTINST3(instruction, RMval, RNval, RD, RM, RN, cvin)` is the dominant visible API. It is used for three-register data-processing tests, shifted-register tests, comparison-style tests, and signed multiply-high tests. Visible call sites pass destination/source register lvalues such as `r0`, `r1`, `r2`, `r3`, `r8`, and `r9`, plus input carry/overflow selector `cv` or `0`.
- `TESTINST4(instruction, RMval, RNval, RSval, RD, RM, RN, RS, cvin)` appears in the register-controlled barrel-shifter tests and in four-register multiply-accumulate/subtract tests such as `smmla`, `smmlar`, `smmls`, and `smmlsr`.
- `TESTINST2(instruction, RMval, RD, RM, cvin)` is used for one-source operations including immediate-shift aliases, `rbit`, `rev`, `rev16`, and `revsh`.
- `TESTINST1(instruction, RD, cvin)` is used for immediate constant forms of `mov{,s}.w` and `mvn{,s}.w`, where the assembly literal itself encodes the tested immediate.
- `TESTINST4_2OUT(instruction, RDval, RD2val, RMval, RSval, RD, RD2, RM, RS, cvin)` is used only in this chunk's `UMAAL` section to validate a two-register result pair.
- `TESTCARRY` and `TESTCARRYEND` bracket repeated tests over `cv = 0..3`. This chunk begins before a matching `TESTCARRYEND` at line 4188, so its first visible statements depend on an open loop from the previous chunk.
- Standard `printf` labels are the only visible C library calls.
- Direct `__asm__ __volatile__` appears for `nop` and `nop.w`, with `"memory","cc"` clobbers to prevent removal/reordering and to model condition-code effects.

## Control Flow

Control flow is a single straight-line execution sequence inside `main`, with repetition supplied by macro expansion and `TESTCARRY` loops. There are no visible branches, function calls into project-local code, or error paths in this chunk.

The visible order is:

- Completion of `AND{S}.W` shifted-register cases, ending the carry/overflow sweep at line 4188.
- Full carry-swept shifted-register logical blocks for `ORR{S}.W`, `EOR{S}.W`, `BIC{S}.W`, and `ORN{S}.W`.
- Carry-swept wide shift/rotate blocks for `LSL{S}.W`, `LSR{S}.W`, `ASR{S}.W`, and `ROR{S}.W`.
- Carry-swept `MVN{S}.W` and `MOV{S}.W` with shifted register operands.
- Carry-swept flag-only test/comparison blocks for `TST.W`, `TEQ.W`, `CMP.W`, and `CMN.W`.
- Carry-swept modified-immediate blocks for `MOV{S}.W Rd, #constT` and `MVN{S}.W Rd, #constT`.
- Non-carry-loop bit/byte operations: `RBIT`, `REV`, `REV16`, and `REVSH`, each with low-register and high-register encodings where applicable.
- Direct `NOP` and `NOP.W` smoke tests.
- Multiply/multiply-accumulate tail: `SMMUL`, `SMMULR`, `UMAAL`, `SMMLA`, `SMMLAR`, `SMMLS`, and `SMMLSR`.
- `return 0;` at line 6663.

## Tested Instruction Families

The logical shifted-register blocks use dense Cartesian-style input coverage. `ORR`, `EOR`, `BIC`, and `ORN` each test both flag-setting and non-flag-setting `.w` forms across `lsl`, `lsr`, and `asr` shifts with immediate amounts `#0`, `#1`, `#15`, and `#31`. Inputs include patterned values such as `0x31415927`, `0x27181728`, sign-bit-heavy values such as `0x80000000`, all-zero and all-one values, and complementary high-bit cases.

The wide shift/rotate blocks cover register-form `lsl.w`, `lsr.w`, `asr.w`, and `ror.w` plus flag-setting variants. Shift counts include important ARM edge cases: `0`, `1`, `2`, `31`, `32`, `33`, `63`, `64`, `255`, `256`, and `257` where relevant. The `ASR` tests include negative/all-ones values, positive sign-bit-clear values, and small values to expose sign extension and carry behavior.

The `MVN{S}.W` and `MOV{S}.W` shifted-register section mirrors the shift coverage across `lsl`, `lsr`, `asr`, and `ror` with operand values chosen to stress zero results, sign-bit propagation, and rotated high bits.

`TST.W`, `TEQ.W`, `CMP.W`, and `CMN.W` use `TESTINST3` even though architecturally they do not write a general-purpose result. They are grouped under `TESTCARRY`, indicating this source checks how input C/V are preserved or overwritten along with N/Z/C/V result flags for logical and arithmetic comparisons.

The modified-immediate `MOV/MVN` section uses constants that match Thumb-2 immediate encodings and replicated-byte patterns: `0x00000000`, `0x000000FF`, `0x0000007F`, `0x00FF00FF`, `0x007F007F`, `0x43434343`, `0x93939393`, rotated/placed byte values such as `0x93000000`, `0x04300000`, `0x00930000`, and low-byte forms `0x00000093` and `0x00000043`.

The bit/byte reversal section tests `rbit`, `rev`, `rev16`, and `revsh` with zero, all ones, sign-bit-only, low-bit-only, fixed patterns, and repeated pseudo-random constants. `REV`, `REV16`, and `REVSH` are tested with low-register pairs (`r0`, `r1`) and high-register pairs (`r8`, `r9`), exposing both T1/T2 encoding forms.

The multiply tail covers signed high-word multiply variants (`smmul`, `smmulr`), unsigned multiply-accumulate long with two output registers (`umaal`), and signed most-significant-word multiply accumulate/subtract variants (`smmla`, `smmlar`, `smmls`, `smmlsr`). It mixes boundary operands with a long table of constants, likely generated to catch arithmetic, rounding, and accumulator edge cases.

## State And Data Flow

The chunk relies on local register-holder variables declared earlier in the file: visible macro calls reference `r0`, `r1`, `r2`, `r3`, `r8`, and `r9`. These are passed by macro name so the macro expansion can load initial values, execute inline assembly, read CPSR, and print post-instruction state.

`cv` is scoped by `TESTCARRY`. In this chunk it is visible as a loop variable for each carry-swept section. Because the first line is inside an already-open carry loop, the initial `cv` binding is a cross-chunk dependency.

The tested data is immediate numeric input. There are no visible heap allocations, global state mutations, file I/O, or external runtime configuration. The observable output is stdout text produced by the macros and section `printf` calls.

Condition-code state is central. The macro calls pass a `cvin` value, usually `cv` in carry-swept sections or `0` for pure value tests. The N/Z/C/V state after each inline assembly instruction is expected to be captured by macro code outside this chunk.

## Dependencies

- Depends on earlier macro definitions for all `TESTINST*`, `TESTCARRY`, and `TESTCARRYEND` behavior, including register initialization, CPSR manipulation/capture, and printf formatting.
- Depends on earlier declarations of register scratch variables and on being compiled for an ARM/Thumb target where the listed Thumb-2/V6 instructions assemble.
- Depends on GNU-style inline assembly support, including `.w` instruction suffixes and condition-code/memory clobber syntax.
- Depends on libc `printf` for reporting.
- Implicitly depends on Valgrind's ARM frontend/test harness expectations: the source is under `none/tests/arm`, and the output format is likely matched by Valgrind regression expected-output files outside this chunk.

## Risks And Edge Cases

- The chunk boundary starts mid-`TESTCARRY` block. Any standalone analysis or extraction from line 4027 would be syntactically incomplete and would miss the opening `TESTCARRY` plus the `AND{S}.W` banner and earlier operand rows.
- The test volume is high: this chunk alone contains thousands of macro invocations. It is valuable for decoder coverage but can make expected-output maintenance brittle if macro formatting or instruction aliases change.
- Assembly strings use exact mnemonics, spacing, register choices, and `.w` suffixes. Toolchain assembler aliasing changes could alter accepted syntax or printed behavior.
- Flag behavior is highly architecture-specific. Instructions with `S` suffix, comparison instructions, shift amounts `0/32/256`, and rotate counts are especially sensitive to ARM architectural corner cases and Valgrind emulation correctness.
- `CMP.W`, `CMN.W`, `TST.W`, and `TEQ.W` are invoked through a macro shape that includes destination-style parameters; correctness depends on the macro tolerating instructions that do not write `RD`.
- `NOP` and `NOP.W` direct inline assembly has no macro-captured CPSR print; it only checks assembly/execution reachability and relies on barriers/clobbers to keep the instructions present.
- The long multiply-accumulate constant tables are opaque in this chunk. Without an oracle visible here, it is unclear whether the constants were handpicked, generated, or paired with expected mathematical properties.

## Unresolved Cross-Chunk References

- The opening of the `AND{S}.W` section, its `printf`, and `TESTCARRY` begin before line 4027. The first 162 visible lines are only the tail of that section.
- Definitions for `TESTINST1`, `TESTINST2`, `TESTINST3`, `TESTINST4`, `TESTINST4_2OUT`, `TESTCARRY`, and `TESTCARRYEND` are outside this chunk.
- Declarations and initialization of `r0`, `r1`, `r2`, `r3`, `r8`, `r9`, and any CPSR helper state are outside this chunk.
- File-level includes, compiler attributes, target mode setup, and any comments explaining expected run environment are outside this chunk.
- Expected-output files and build harness rules that consume this stdout are outside this chunk.

