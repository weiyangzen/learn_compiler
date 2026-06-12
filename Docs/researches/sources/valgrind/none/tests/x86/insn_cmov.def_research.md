# Research: sources/valgrind/none/tests/x86/insn_cmov.def

## Purpose

`insn_cmov.def` defines expected behavior for IA-32 conditional move instructions. It verifies that Valgrind decodes `cmovcc` forms and evaluates x86 condition codes from `eflags` correctly for register and memory sources across 16-bit and 32-bit destinations.

## Important APIs/Data Structures

The important structure is the declarative record format: `cmovcc eflags[mask,value] : source destination => result`. The condition-code matrix includes aliases and negated forms such as `cmova`, `cmovbe`, `cmovc`, `cmove`, `cmovg`, `cmovl`, `cmovno`, `cmovnp`, `cmovns`, `cmovnz`, `cmovo`, `cmovp`, `cmovs`, and `cmovz`.

## Control Flow

There is no local execution flow. The generator should iterate over records, seed the specified flags, execute one conditional move, and verify whether the destination retained its old value or took the source value according to the condition.

## Dependencies

The file depends on the instruction-test generator's typed operand parser, IA-32 assembler support for `cmovcc`, and correct mapping of `eflags` masks to CF, ZF, SF, OF, and PF. The source itself does not include C headers or call project APIs.

## Integration Points

It integrates with Valgrind's x86 conditional-code implementation and VEX's lazy flag evaluation. The records exercise both register and memory read paths, so failures can point to decoder, flag-thunk, or load-side modeling issues.

## Risks

The high-risk area is condition inversion and alias handling, especially signed conditions that combine SF and OF and greater/less conditions that also include ZF. Another risk is comparing destination changes without also proving that untaken memory-source moves do not incorrectly fault or load in generated tests.

## Test/Build Signals

Useful signals are generated tests that assemble on x86, produce expected output for every enabled `cmovcc` condition, and remain stable when Valgrind changes its flag propagation or conditional-move translation logic.
