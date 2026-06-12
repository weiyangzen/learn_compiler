# Research: sources/nasm/misc/genfma.pl

## Purpose
Generates instruction-table rows for FMA packed and scalar instruction variants, including operand order permutations, vector widths, element suffixes, and opcode values.

## Important APIs/Data Structures
Uses `%packed_insns` and `%scalar_insns` maps from instruction prefix to base opcode. Derived fields include operand order strings, VEX width, register class, suffix, and feature flags.

## Control Flow
For each packed opcode family, it walks `132`, `213`, and `231` orders plus swapped-source variants, then emits PS/PD forms for XMM/YMM widths. Scalar generation follows the same order logic for SS/SD forms and increments opcodes by `0x10` per order group.

## Dependencies
Requires Perl and knowledge of NASM instruction table formatting. No external files are read.

## Integration Points
Developer tool for expanding repetitive FMA instruction definitions that can be inserted into `insns.dat`.

## Risks
Opcode arithmetic and operand-order expansion are encoded manually. Any architectural change in FMA encodings or metadata flags requires script updates.

## Test/Build Signals
Generated rows should pass `fmtinsns.pl`, assemble through the instruction table generator, and match known FMA opcode encodings in instruction tests.
