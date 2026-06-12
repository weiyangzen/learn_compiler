# Research: sources/valgrind/none/tests/x86/insn_mmx.def

## Purpose

`insn_mmx.def` defines baseline MMX instruction behavior for Valgrind's x86 instruction tests. It focuses on 64-bit MMX registers, packed integer arithmetic, packing/unpacking, comparisons, logical operations, shifts, and MMX memory transfer forms.

## Important APIs/Data Structures

The important data structure is the fixture line format with typed atoms such as `mm.uq`, `mm.sd`, `mm.sw`, `mm.sb`, `m64.uq`, `m64.sd`, `m32.sd`, and scalar register operands. Covered mnemonics include `movd`, `movq`, `packss*`, `packuswb`, `padd*`, `pand`, `pandn`, `pcmpeq*`, `pcmpgt*`, `pmaddwd`, `pmulh*`, `pmullw`, `por`, `psll*`, `psra*`, `psrl*`, `psub*`, `punpck*`, and `pxor`.

## Control Flow

There is no executable control flow. The external test generator should load MMX and memory operands, run a single instruction form, and compare the resulting MMX register or memory destination with the declared expected vector.

## Dependencies

The file depends on the MMX-aware fixture parser and a test environment where IA-32 MMX instructions can assemble and execute or be translated by Valgrind. It assumes the harness handles MMX/x87 shared register state and any required `emms` cleanup.

## Integration Points

It integrates with Valgrind's MMX decoder and packed-integer IR helpers. It is also a companion to the SSE and SSE2 definition files because many packed integer semantics were later mirrored in XMM forms.

## Risks

Risks include lane-order mistakes, signed-vs-unsigned saturation confusion, shift count interpretation, and stale expected values for wraparound arithmetic. Because MMX aliases x87 state, generated tests must avoid leaking MMX state into unrelated FPU cases.

## Test/Build Signals

Useful signals are generated tests that assemble all enabled MMX forms, produce deterministic vector outputs, and catch regressions in saturating add/subtract, packed comparisons, unpack lane order, and variable-count shifts.
