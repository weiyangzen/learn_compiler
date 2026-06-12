# Research: sources/valgrind/none/tests/amd64/insn_mmx.def

## Purpose

This definition file is a data-driven amd64 regression suite for Valgrind's MMX instruction handling. It enumerates operand forms, initial vector/register/memory values, and expected post-instruction results for 64-bit MMX operations.

## Important APIs/Data Structures

The file is not C code; its primary interface is the local instruction-test definition syntax: `<mnemonic> <operand>[values] <operand>[values] => <result-slot>.<type>[expected]`. Operand tags such as `mm`, `m64`, `m32`, `r64`, `r32`, and `imm8` describe the storage class, while suffixes such as `.sb`, `.ub`, `.sw`, `.uw`, `.sd`, `.ud`, and `.uq` describe signedness and lane width.

The table covers MMX data movement (`movd`, `movq`), packing and saturation (`packssdw`, `packsswb`, `packuswb`), arithmetic (`padd*`, `psub*`, `pmul*`, `pmaddwd`), comparisons (`pcmpeq*`, `pcmpgt*`), logical operations (`pand`, `pandn`, `por`, `pxor`), shifts (`psll*`, `psrl*`, `psra*`), and unpacking (`punpck*`).

## Control Flow

There is no runtime control flow in the file itself. The surrounding Valgrind test generator or runner parses each non-comment line independently, emits an executable instruction case, initializes the specified operands, runs the instruction, and compares the captured destination/result slot against the expected value after `=>`.

## Dependencies

The file depends on the amd64 instruction-test harness that understands the `.def` grammar and can allocate MMX registers, integer registers, memory operands, and immediates. It also depends on host/tool support for MMX instructions and on deterministic formatting of expected vector values.

## Integration Points

This file integrates with the Valgrind `none/tests/amd64` generated instruction tests. It is likely paired with generated binaries and expected stdout files in the same directory family; the harness uses the mnemonic and operand descriptors here to exercise Valgrind's amd64 decoder, IR translation, and result comparison for MMX behavior.

## Risks

The cases focus on representative lane values rather than exhaustive input ranges. Saturating arithmetic, signed comparison, shift-count handling, and MMX-to-integer/memory move widths are the highest-risk areas because small signedness or truncation mistakes can still pass many ordinary cases. Any change to the parser grammar or operand type names would break this file even though the semantic cases remain valid.

## Test/Build Signals

A useful signal is successful generation and execution of the amd64 MMX instruction test with stdout matching its expected output. Failures should be interpreted by mnemonic and operand form: register-register and memory-register pairs are intentionally adjacent, so one-sided failures can isolate memory decoding or load/store handling from core instruction semantics.
