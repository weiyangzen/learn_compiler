# Research: sources/valgrind/none/tests/arm/v6intARM.c

## Purpose
`v6intARM.c` is a Valgrind `none` tool regression test for ARM-state ARMv6/ARMv7 integer instruction decoding and execution semantics. It runs a large deterministic sequence of inline-assembly instructions, captures destination registers and CPSR flags, and prints those observations so Valgrind's test harness can compare them against `v6intARM.stdout.exp`.

The file is intentionally not an application library. Its value is as an executable oracle for ARM integer operations under Valgrind: if instruction lifting, flag propagation, barrel-shifter behavior, or multiply/bitfield/extend semantics regress, the expected stdout comparison should change or fail.

## Important APIs/Data Structures
The file includes only `<stdio.h>` and defines a macro-based test DSL around GCC inline assembly:

- `TESTINST2(instruction, RMval, RD, RM, carryin)` executes an instruction with one explicit input register and one destination register. It preloads `RM`, initializes `RD` to `0x55555555` to expose partial writes, controls the CPSR carry bit from `carryin`, runs the instruction string, reads `RD` and CPSR, and prints a normalized result line.
- `TESTINST3(instruction, RMval, RNval, RD, RM, RN, carryin)` is the two-input-register variant used for binary arithmetic, shifts, multiply, and extension-with-add operations.
- `TESTINST4(instruction, RMval, RNval, RSval, RD, RM, RN, RS, carryin)` is the three-input-register variant used for barrel-shifter operand forms, multiply-accumulate, and related instructions.
- `TESTINST4_2OUT(instruction, RDval, RD2val, RMval, RSval, RD, RD2, RM, RS, carryin)` handles instructions that update a register pair, such as long multiply and accumulate forms.
- `TESTCARRY` / `TESTCARRYEND` wrap a two-iteration carry-in loop for instructions where incoming carry should be tested.

The only runtime function is `main(int argc, char **argv)`. `argc` and `argv` are unused. The data model is a stream of immediate constants embedded in macro calls rather than shared arrays or structs; that keeps each expected result tied directly to its instruction text.

## Control Flow
Execution is linear. `main` prints a heading for each instruction family, then expands many macro calls into inline assembly blocks and `printf` result records. There is no branching except the `TESTCARRY` loops.

The early sections cover basic data processing and flags: `mov`, `cpy`, `mvn`, `adds`, and `adcs`. The shift sections then exercise `lsl`, `lsr`, `asr`, and `ror` in register and immediate forms, with both flag-setting and non-flag-setting variants. These cases deliberately include edge shift amounts such as `0`, `1`, `31`, `32`, `33`, `63`, `64`, `255`, `256`, and `257` to stress ARM's register-shift masking and carry-out rules.

The middle of the file tests shifted operands in data-processing instructions, then integer multiply families: `mul`, `mla`, `mls`, `umull`, `smull`, `umlal`, `smlal`, `smlald`, `smlaldx`, `smlsld`, and `smlsldx`. Long multiply tests use the two-output macro to report low/high register results.

The later sections cover count/extend/bitfield and byte-order operations: `clz`, `uxtb`, `sxtb`, `uxth`, `sxth`, `uxtb16`, `sxtb16`, `bfi`, `bfc`, `sbfx`, `ubfx`, `smulbb`, `sxtab`, `uxtab`, `sxtah`, `uxtah`, `rbit`, `rev`, `rev16`, and `revsh`. It also includes decode-only style checks for `pld` addressing forms and conditionally executed `nop` variants, where the success criterion is that Valgrind accepts the instruction stream without producing a decode failure.

The final stress blocks exercise signed high-word multiply and multiply-accumulate/subtract families, including `smmul`, `smmulr`, `umaal`, `smmla`, `smmlar`, `smmls`, and `smmlsr`, using a mix of simple boundary values and many fixed-looking hexadecimal test vectors.

## Dependencies
This source depends on GCC-compatible ARM inline assembly and assembler support for ARM state instructions. The automake entry for the ARM tests builds `v6intARM` with `-g -O0 -mcpu=cortex-a8 -marm`, which is important because many tested mnemonics and encodings are ARM-state and CPU-feature-sensitive.

The test also depends on being run on an ARM-capable target or compatible test environment. It reads and writes CPSR state with `mrs`, `msrne cpsr_fs`, and `msreq cpsr_fs`, uses named ARM registers such as `r0` through `r3`, and lists those registers plus `cc` and `memory` as clobbers. Those constructs are not portable to non-ARM native compilation.

Runtime dependencies are minimal: standard output and C library `printf`. Regression dependencies are the companion Valgrind test metadata `v6intARM.vgtest` and expected output `v6intARM.stdout.exp`.

## Integration Points
`v6intARM.c` integrates with Valgrind's `none/tests/arm` regression suite as the `v6intARM` check program. The local `Makefile.am` lists it in `check_PROGRAMS`, includes its `.vgtest` and `.stdout.exp` files in distributed test data, and applies ARM-specific CFLAGS.

The `.vgtest` file selects `prog: v6intARM` and runs it with quiet Valgrind options (`vgopts: -q`). The important integration contract is stdout stability: every macro prints the instruction string, observed destination register value, input values, carry-in value, masked CPSR value, and decoded `N`, `Z`, `C`, `V` flag letters. The expected stdout file is large, so small semantic or formatting changes can produce broad regression diffs.

The file complements `v6intThumb.c`, which targets similar instruction coverage in Thumb mode. Together they protect Valgrind's ARM front end across instruction-set states, but this file is specifically the ARM-state variant.

## Risks
The biggest risk is that inline assembly constraints and clobber declarations must stay exact. The macros force fixed registers via stringified register names and use early-clobber outputs; incorrect clobbers or register choices can let the compiler allocate overlapping registers and corrupt the test oracle rather than Valgrind.

CPSR manipulation is delicate. The macros set the incoming carry flag by first testing `carryin` and then conditionally writing CPSR flag bits. Any change to the flag setup sequence can alter all flag-sensitive expected output, especially for zero shifts, register shifts above 32, `adc`, and flag-setting multiply or bitfield cases.

Instruction availability is target-sensitive. The build uses `-mcpu=cortex-a8 -marm`; removing or weakening that may break assembler acceptance for instructions such as `rbit`, `bfi`, `ubfx`, `smlald`, `smmul`, `smmla`, and `pld` forms. Conversely, adding newer instructions without matching CPU flags could make the test fail at build time.

The `pld` cases intentionally have no data-result oracle. They only prove that the decoder accepts selected prefetch encodings without complaint, so they can miss semantic issues beyond decode and address-form handling.

Formatting is part of the test surface. The harness compares stdout, so changing headings, spaces in instruction strings, CPSR masking, or line ordering is a behavioral change even if the executed instructions are unchanged.

## Test/Build Signals
Strong build signal: compile the ARM test program through the Valgrind test makefile path so it receives the intended `v6intARM_CFLAGS = $(AM_CFLAGS) -g -O0 -mcpu=cortex-a8 -marm`.

Strong regression signal: run the Valgrind `none/tests/arm/v6intARM.vgtest` case and compare stdout against `none/tests/arm/v6intARM.stdout.exp`. The `.vgtest` uses quiet Valgrind output, making stdout comparison focused on this program's result lines.

Expected-output scale is significant: `v6intARM.stdout.exp` contains 1131 lines, while the source contains 1493 lines. This indicates broad coverage and means changes should be validated by a full expected-output diff rather than spot-checking a few instruction families.

A useful local sanity signal after editing is that the report source still compiles for ARM with GCC-compatible inline assembly and that every added instruction case produces deterministic text. On non-ARM hosts, build verification may require cross-compilation or the project's configured ARM test environment.
